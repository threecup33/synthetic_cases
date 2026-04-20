# 备库I/O瓶颈引发主库WAL积压最终导致磁盘满与连接拒绝

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `data_directory` = `/gaussdb/data/db1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | surface |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-02** → **OB-036**: 备库存储I/O性能不足，导致WAL日志回放速度跟不上主库发送速度，replay_lsn持续落后于sent_lsn。
- **C3-RC-06** → **OB-025**: 由于备库复制延迟（replay_lsn落后），主库需要保留更多未同步的WAL日志，无法被checkpoint清理，导致pg_xlog/pg_wal目录持续增长。
- **OB-036** → **OB-034**: replay_lsn与sent_lsn的差距持续扩大，直接表现为复制延迟（replication lag）持续升高。
- **OB-025** → **OB-024**: WAL目录的异常增长占用了大量磁盘空间，导致数据库所在分区的磁盘使用率快速上升并超过告警阈值（如90%）。
- **OB-024** → **OB-042**: 磁盘空间耗尽后，数据库进程无法写入新的WAL日志或数据文件，导致新连接无法建立，现有连接上的新事务也会失败，表现为客户端连接被拒绝。
- **OB-034** → **OB-004**: 复制延迟告警触发后，DBA检查业务，发现部分依赖备库读的查询响应时间变长，因为备库数据落后。
- **OB-004** → **OB-005**: 随着主库磁盘压力增大，I/O等待加剧，导致主库上的某些写事务或复杂查询执行时间异常延长，长时间处于running状态。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 检查归档状态：`gsql -c "SELECT * FROM pg_stat_archiver;"` 显示 last_archived_time 正常，last_failed_time 为NULL，且归档目录下有持续更新的文件。执行 `ps aux | grep archive` 确认归档进程 walwriter/archiver 运行正常，无阻塞迹象。这表明WAL积压并非由归档失败引起。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: 检查临时文件目录：`du -sh $PGDATA/base/pgsql_tmp` 显示目录大小正常（仅几百MB）。查询 `SELECT datname, temp_files, temp_bytes FROM pg_stat_database;` 显示近期temp_files生成量无突增。磁盘空间主要被 `$PGDATA/pg_xlog` 目录占用，而非临时文件目录。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1) 主备复制延迟持续超过5分钟（OB-034）。2) 主库数据库磁盘使用率超过90%（OB-024）。DBA尝试连接主库执行检查，发现部分新连接失败（OB-042）。

**观察到的现象**: OB-034, OB-024, OB-042

### 排查过程 [T+10m]

首先通过gsql连接尚存的主库会话，检查磁盘空间和复制状态。初步怀疑是归档失败或临时文件导致空间不足。

**观察到的现象**: OB-036, OB-025

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -p 26000 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -p 26000 -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog /gaussdb/data/db1/base/pgsql_tmp
```

```sql
gsql -p 26000 -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database;"
```

**关键发现**: 1) `/gaussdb/data` 使用率95%，其中 `pg_xlog` 目录占用超过300GB。2) 复制状态显示备库replay_lsn严重落后于sent_lsn（OB-036），延迟约500MB。3) 归档进程状态正常，最后一次归档成功就在几分钟前。4) 临时文件目录大小正常，仅200MB。

**考虑的假设**: C3-RC-01, C3-RC-02
**排除的假设**: C3-RC-01 (归档正常), C3-RC-02 (临时文件不多)

### 排查过程 [T+25m]

排除归档和临时文件问题后，聚焦复制延迟。登录备库检查其负载和I/O状态。同时观察主库业务影响。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
ssh standby_node 'iostat -x 1 5'
```

```sql
ssh standby_node 'top -b -n 1 | head -20'
```

```sql
gsql -p 26000 -c "SELECT query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -p 26000 -c "SELECT pg_current_xlog_location(), pg_xlog_location_diff(pg_current_xlog_location(), replay_lsn) AS lag_bytes FROM pg_stat_replication;"
```

**关键发现**: 1) 备库磁盘 `await` 指标持续超过200ms，`%util` 接近100%，表明存储I/O存在严重瓶颈（E1-RC-02）。2) 主库上出现多个活跃查询等待I/O（wait_event_type='IO'），响应时间变长（OB-004），部分简单UPDATE语句也长时间running（OB-005）。3) 复制延迟字节数仍在增长。

**考虑的假设**: E1-RC-02

### 根因确认 [T+40m]

串联所有证据，确认根因链条。主库因备库I/O慢而无法清理WAL，导致磁盘满，进而引发连接拒绝和主库性能下降。

**确认根因**: C3-RC-06, E1-RC-02
**证据**: 1) 根本原因1（E1-RC-02）：备库 `iostat` 显示存储I/O性能严重不足，是导致 `replay_lsn` 落后的直接原因。2) 根本原因2（C3-RC-06）：由于 `wal_keep_segments` 机制和备库延迟，主库必须保留大量WAL，`pg_xlog` 目录膨胀占满磁盘。3) 因果链完整：备库I/O瓶颈 -> 复制延迟 -> 主库WAL保留 -> 磁盘满 -> 连接拒绝。

### 修复措施

紧急清理磁盘并解决备库瓶颈。

**修复操作**:

- 1. 紧急在主库执行检查点并尝试清理旧WAL（效果有限，因为备库延迟未解决）：`gsql -p 26000 -c 'CHECKPOINT;'`
- 2. 临时扩大主库磁盘空间（云盘扩容）或迁移部分日志（风险高，非标准操作）。
- 3. 优化备库存储：经排查发现备库虚拟机磁盘配置为低速云盘，立即迁移备库数据目录至高性能SSD磁盘。
- 4. 重启备库GaussDB进程以应用新的存储位置：`gs_ctl restart -D /new_ssd_path/data -Z standby`
- 5. 监控复制延迟，待延迟消除后，主库 `pg_xlog` 目录空间被自动回收，磁盘使用率恢复正常。
- 6. 长期措施：将备库存储升级为高性能盘，并设置更积极的磁盘空间监控告警。
