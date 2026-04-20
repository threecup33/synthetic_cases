# 主备延迟致WAL积压，最终触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `0`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于网络带宽不足或备库I/O能力不足，导致备库回放WAL日志的速度远低于主库产生WAL日志的速度，主备之间的LSN差距持续拉大，表现为复制延迟持续升高。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有尚未被所有备库接收和应用的WAL日志文件，以确保数据一致性。当主备复制延迟持续升高时，备库落后的LSN越来越多，导致主库pg_xlog（或pg_wal）目录下积压了大量无法被删除的WAL日志文件，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录是数据库数据目录的一部分，其大小异常增长会直接占用大量磁盘空间。当积压的WAL日志文件总量超过磁盘可用空间时，最终导致整个数据盘或系统盘的磁盘使用率超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的 `/data` 分区磁盘使用率达到 95%，超过预设的 90% 告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库数据目录的空间占用情况，发现 `pg_xlog` 目录异常巨大。同时检查主备复制状态。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_current_xlog_location();"
```

**关键发现**: 1. `/data/gaussdb/data/db1/pg_xlog` 目录占用超过 200GB。2. 查询 `pg_stat_replication` 显示备库（Standby）状态为 `streaming`，但 `replay_lag` 显示延迟高达数小时，`replay_lsn` 远落后于主库的 `pg_current_xlog_location()`。3. 主库的 `max_size_for_xlog_prune` 和 `wal_keep_segments` 均为默认值0，意味着WAL的清理完全依赖于备库的消费进度。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀）：通过 `SELECT pg_database_size('db1');` 和 `SELECT pg_size_pretty(pg_total_relation_size('big_table'));` 检查，用户表空间增长正常，与WAL目录的异常增长规模不匹配。, C3-RC-05（日志文件无限增长）：检查 `pg_log` 目录，大小正常，且已配置日志轮转。

### 根因确认 [T+20m]

进一步排查备库延迟的根本原因。登录备库检查系统资源和回放进程状态。

**确认根因**: C3-RC-06
**证据**: 1. 在备库执行 `top` 命令发现磁盘 `%util` 持续接近100%，`iowait` 很高，表明备库存储I/O是瓶颈。2. 备库 `pg_stat_wal_receiver` 视图显示接收WAL正常，但回放缓慢。3. 结合主库观察到的巨大WAL目录积压和极高的复制延迟，确认根因是备库I/O性能不足导致复制延迟，进而阻塞了主库WAL日志的正常回收，最终占满磁盘空间。

### 修复措施

采取临时和长期措施解决空间问题和复制延迟。

**修复操作**:

- 【临时】在主库执行 `SELECT pg_switch_xlog();` 多次，强制切换WAL段并尝试触发清理（但受限于备库延迟，效果有限）。
- 【临时】紧急联系存储管理员，检查并优化备库存储的I/O性能（如调整RAID策略、检查是否有坏盘）。
- 【长期】考虑调整主库参数，如适当增加 `wal_keep_segments` 以防止在延迟时WAL被过早删除，但这不能解决根本问题。
- 【根本】规划对备库进行硬件升级或迁移至更高性能的存储，以匹配主库的写入负载。
