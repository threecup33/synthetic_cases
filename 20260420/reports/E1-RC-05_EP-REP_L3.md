# 逻辑复制冲突阻塞回放导致主备延迟与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_size_for_xlog_prune` = `0`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 备库在应用WAL日志时，遇到逻辑复制冲突（如主键冲突、唯一约束冲突），回放进程被阻塞，无法消费WAL sender发送的日志，导致逻辑复制槽中的WAL位置（restart_lsn）无法向前推进，产生积压。
- **OB-038** → **OB-025**: 由于逻辑复制槽积压，主库无法删除已被备库积压的WAL日志文件，这些文件持续保留在pg_xlog（或pg_wal）目录下，导致该目录占用空间不断增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接消耗了存储空间，导致存放WAL日志的文件系统使用率超过告警阈值（如90%）。
- **OB-024** → **OB-037**: 归档进程（archive_command）尝试将WAL日志归档到远程存储时，由于本地WAL目录所在磁盘空间不足，导致归档命令执行失败（例如，cp命令因目标文件系统满而失败）。
- **OB-037** → **OB-034**: 归档命令失败会阻塞主库的WAL回收，进一步加剧WAL的保留。同时，备库回放进程因冲突而卡住，无法应用新的WAL，导致备库的replay_lsn与主库的sent_lsn之间的差距（复制延迟）持续增大。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用 `gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 查询复制状态，发现sent_lsn与flush_lsn/replay_lsn差距巨大，但使用 `sar -n DEV 1 5` 和 `ifstat` 监控主备间网络流量，发现带宽利用率远未达到上限（例如，千兆网卡，流量仅50Mbps）。同时，通过 `ping -c 10 <备库IP>` 和 `mtr <备库IP>` 检查网络质量，未发现明显的延迟或丢包。因此排除网络带宽问题。

## 诊断过程

### 告警触发 [T+0m]

监控系统连续告警，显示主备复制延迟（replay_lag）从几分钟持续增长到数小时。同时，主库节点的WAL目录所在磁盘使用率超过90%阈值告警。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+15m]

DBA登录主库，首先检查复制状态和网络状况，怀疑是网络问题。接着检查WAL目录和归档状态。

**观察到的现象**: OB-034, OB-025, OB-037, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
sar -n DEV 1 5
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour';"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 1. 复制状态显示备库replay_lsn停滞不前，与sent_lsn差距巨大。2. 网络带宽充足，无丢包。3. WAL目录占用空间异常大（例如200GB）。4. pg_stat_archiver显示最近归档命令频繁失败。5. 存在一个逻辑复制槽，其restart_lsn远落后于当前WAL位置。

**考虑的假设**: E1-RC-01, E1-RC-05
**排除的假设**: E1-RC-01 (证据见red_herrings部分)

### 根因确认 [T+45m]

DBA登录备库，检查回放进程日志和应用状态，定位到具体的冲突。

**确认根因**: E1-RC-05
**证据**: 在备库的 `pg_log/postgresql-*.log` 中发现持续的错误日志：`ERROR: duplicate key value violates unique constraint "pk_orders"`。查询 `gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE application_name = 'walreceiver' OR application_name LIKE 'walsender%';"` 发现walsender进程状态正常，但备库回放进程（startup进程）处于 `waiting` 状态。进一步查询冲突表的数据，发现主库在某个时间点执行了 `INSERT ... ON CONFLICT DO NOTHING`，但备库由于逻辑复制冲突处理机制，该条WAL日志被阻塞，导致后续所有WAL都无法应用。

### 修复措施

解决逻辑复制冲突，恢复备库回放，清理积压的WAL。

**修复操作**:

- 在备库上，使用 `gsql -d postgres -c "SELECT pg_replication_origin_advance('逻辑复制源名称', '冲突WAL的LSN位置');"` 跳过导致冲突的单个事务（需评估数据一致性风险）。
- 或者，在备库上手动修正冲突数据（如删除重复的主键记录），然后重启备库回放进程（`gs_ctl restart -D /gaussdb/data/db1 -m fast`）。
- 冲突解决后，监控 `pg_stat_replication` 确认replay_lsn开始追赶。
- 主库上，待复制延迟消除后，WAL日志被正常清理，磁盘使用率下降。
- 建议：审查应用逻辑，避免在逻辑复制拓扑中产生此类冲突；或配置逻辑复制冲突处理策略。
