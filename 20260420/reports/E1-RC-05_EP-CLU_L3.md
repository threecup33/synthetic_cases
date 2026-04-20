# 逻辑复制冲突致WAL积压与磁盘满，最终触发备库拒接管的集群不可用事件

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_size_for_xlog_prune` = `0`
  - `enable_slot_log` = `on`
  - `cluster_disk_alarm_threshold` = `85`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 逻辑复制冲突导致备库回放进程（WAL receiver/apply）卡住，无法消费WAL日志，使得逻辑复制槽的confirmed_flush位置停滞不前，WAL日志在槽位中持续积压。
- **OB-038** → **OB-025**: 由于逻辑复制槽积压，主库无法清理已被积压的WAL日志文件（pg_xlog/pg_wal），导致WAL目录下的文件数量持续增加，占用空间不断增长。
- **OB-025** → **OB-024**: WAL目录位于数据盘，其大小异常增长直接导致数据盘的使用率快速上升，最终超过预设的告警阈值（如85%）。
- **OB-024** → **OB-055**: 当主DN所在节点的磁盘使用率超过阈值（如95%）时，数据库进程可能因无法写入WAL或临时文件而出现异常。在CM（Cluster Manager）发起主备切换时，备DN检测到原主DN节点磁盘空间严重不足，认为其状态不可靠，出于数据安全考虑拒绝接管成为新主。
- **OB-055** → **OB-041**: 主DN因磁盘问题异常，而备DN又拒绝接管，导致该分片（Shard）或整个集群（单节点主备场景）没有可用的主节点，集群服务完全中断，进入不可用状态。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA通过 `gsql -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"` 检查主备同步状态，发现 `sent_location` 与 `write_location` 差距不大，且 `sync_state` 为 'async'。同时，使用 `iftop` 或 `nethogs` 监控主备间网络流量，发现带宽使用率远未达到上限。这些证据表明网络并非瓶颈，排除了 E1-RC-01。初始观察到的 OB-034（复制延迟升高）是由于回放进程被阻塞（冲突）而非网络传输慢造成的。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA登录CM管理节点，执行 `cm_ctl query -Cv` 发现集群状态为 `Unavailable`。具体查看显示其中一个DN分片（例如dn_6001）的主备角色均显示为 `Unknown`，该分片服务完全中断。

**观察到的现象**: OB-041

### 排查过程 [T+10m]

首先检查集群基础状态和网络。通过CM日志发现该分片曾尝试主备切换但失败。登录原主DN节点，发现磁盘使用率告警（OB-024）。检查 `df -h` 确认数据盘使用率达96%。进一步定位到 `pg_xlog` 目录异常巨大（OB-025）。同时，检查原备库状态，发现其 `cm_ctl query` 显示拒绝接管的日志（OB-055）。初步怀疑是网络问题导致同步慢，WAL堆积（OB-034）。

**观察到的现象**: OB-024, OB-025, OB-055, OB-034

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
tail -100 /var/log/cm/cm_server.log
```

```sql
df -h /gaussdb/data/dn1
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
gsql -d postgres -p 15400 -c "SELECT * FROM pg_stat_get_wal_senders();"
```

**关键发现**: 1. 集群状态Unavailable，dn_6001分片无主。2. 原主DN数据盘使用率96%，pg_xlog目录占用超过200GB。3. 原备DN日志显示‘disk alarm threshold exceeded on primary, refuse to switchover’。4. 主备网络连接正常，发送位置与写入位置差距不大。

**考虑的假设**: E1-RC-01
**排除的假设**: E1-RC-01 (通过检查网络流量和WAL发送状态，排除网络带宽不足)

### 根因确认 [T+40m]

排除网络问题后，聚焦于为何WAL会积压。检查主库逻辑复制槽状态，发现有一个用于跨集群订阅的复制槽 `slot_sub` 的 `restart_lsn` 远落后于当前 `pg_current_wal_lsn()`，且 `active` 为 `f`，表明消费者（备库回放进程）已停止（OB-038）。查询 `dbe_perf.replication_slots` 确认该槽位积压了大量WAL。进一步检查备库（原备DN）的 `pg_log`，发现大量错误日志：'ERROR: duplicate key value violates unique constraint "pk_orders"' 和 'FATAL: terminating logical replication worker due to conflict'。这确认了逻辑复制冲突导致回放进程中止。

**确认根因**: E1-RC-05
**证据**: 1. 主库查询：`gsql -d postgres -p 15400 -c "SELECT slot_name, active, restart_lsn, confirmed_flush FROM pg_replication_slots;"` 显示 `slot_sub` 的 `active` 为 false，且 `restart_lsn` 停滞。2. 备库日志（`/gaussdb/data/dn1/pg_log/postgresql-2024-*.log`）中存在明确的唯一键冲突错误和逻辑复制worker因冲突退出的FATAL日志。这表明在备库对目标表 `orders` 进行了直接写入（与同步过来的数据冲突），触发了E1-RC-05，阻塞了回放。

### 修复措施

解决逻辑复制冲突并清理磁盘空间，恢复集群。

**修复操作**:

- 1. 紧急清理磁盘：在主库原节点，临时移动部分归档日志释放空间，使磁盘使用率降至安全线以下。
- 2. 处理复制冲突：在备库上，根据业务规则决定冲突数据的取舍。本例中，选择跳过冲突事务：`gsql -d postgres -p 15401 -c "SELECT pg_replication_origin_advance('pg_xxxx', 'xxxxx::pg_lsn');"` (需根据实际冲突的LSN位置操作)。
- 3. 重新激活复制槽：在备库重启逻辑复制worker或重新订阅。
- 4. 执行主备切换：`cm_ctl switchover -n <node_id> -D <new_primary_data_dir>`，此时备库因磁盘警报解除且冲突处理，同意接管。
- 5. 事后加固：规范逻辑复制使用流程，禁止在订阅端直接修改同步表；设置复制冲突处理策略（如 `max_logical_replication_workers` 和冲突解析函数）；加强磁盘空间监控与自动清理任务。
