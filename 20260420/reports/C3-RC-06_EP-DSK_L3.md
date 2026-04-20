# 备库性能瓶颈导致主库WAL积压与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`
  - `archive_mode` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于备库硬件性能不足，回放WAL日志的速度远低于主库生成WAL的速度，导致sent_lsn与replay_lsn之间的差距持续扩大，复制延迟持续升高。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有未被所有备库应用（replay）的WAL日志，以保证数据一致性。复制延迟导致备库的replay_lsn严重落后，主库无法回收这些WAL日志，使得pg_xlog目录持续累积，大小异常增长。
- **OB-025** → **OB-004**: WAL目录所在的文件系统磁盘空间被大量WAL日志文件占用，剩余空间不足。当数据库需要写入新的WAL日志或数据文件时，I/O操作因磁盘空间紧张而变慢，导致查询响应时间异常升高。
- **OB-004** → **OB-005**: 磁盘I/O性能严重下降，导致需要大量磁盘读写（如全表扫描、排序溢出）的查询长时间处于running状态，无法完成。
- **OB-005** → **OB-024**: 磁盘使用率监控告警被触发，DBA通过系统命令（如df -h）确认数据库所在数据盘使用率已超过95%的告警阈值。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025
- 排除证据: DBA检查了归档配置和日志：1) 使用`gsql -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%archive%';"`确认archive_mode为on且archive_command配置正确。2) 检查`pg_log/postgresql-*.log`，未发现归档命令执行失败的报错。3) 查询`pg_stat_archiver`视图，`last_failed_time`为NULL，`failed_count`为0，且`last_archived_wal`和`last_archived_time`显示归档进程近期有成功活动。这表明WAL日志积压并非由归档失败引起。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率超过95%的告警，告警对象为主数据库节点（Primary）的数据盘。同时，业务团队反馈部分复杂查询响应变慢，偶有超时。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库节点，首先确认磁盘空间使用情况，并定位占用空间最大的目录。随后检查数据库内部状态，包括WAL日志、复制状态和可能阻塞WAL清理的因素。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/* | sort -rh | head -10
```

```sql
gsql -c "SELECT pg_size_pretty(pg_xlog_location_diff(pg_current_xlog_location(), '0/0'));"
```

```sql
gsql -c "SELECT slot_name, active, pg_size_pretty(pg_xlog_location_diff(restart_lsn, '0/0')) AS retained_wal_size FROM pg_replication_slots;"
```

```sql
gsql -c "SELECT application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, pg_xlog_location_diff(sent_lsn, replay_lsn) AS replay_lag_bytes FROM pg_stat_replication;"
```

```sql
gsql -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E "(archive|ERROR|WARNING)"
```

**关键发现**: 1) `/data/gaussdb/data/pg_xlog`目录占用超过200GB，为主要空间消耗者。2) 主备复制状态显示，备库（Standby）的`replay_lsn`严重落后于主库的`sent_lsn`，延迟达数十GB。3) `pg_stat_archiver`显示归档进程运行正常，无失败记录。4) 无逻辑复制槽积压。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01 — 归档进程长期阻塞致WAL无法释放。证据：归档命令配置正确，日志无失败记录，`pg_stat_archiver`视图显示归档活动正常。

### 根因确认 [T+30m]

排除归档问题后，焦点转向主备复制延迟。DBA登录备库节点，检查其资源使用和回放状态，以确定延迟根源。

**确认根因**: C3-RC-06
**证据**: 在备库节点执行`top`和`iostat`命令，发现备库磁盘I/O利用率持续100%，await时间极高。同时，查询`dbe_perf.session_stat`发现大量`WALReceiver`和`Startup`进程处于活跃状态但进展缓慢。结合主库观察到的巨大replay lag，确认根因为备库存储I/O性能严重不足（可能是硬件老化或并发其他任务导致），无法及时回放主库发送的WAL日志，导致主库必须长期保留大量WAL日志，最终耗尽主库磁盘空间。

### 修复措施

临时清理空间并修复备库性能瓶颈。

**修复操作**:

- 【临时】在主库执行检查点并尝试手动清理部分旧WAL（需谨慎，确保备库不再需要的WAL）：`gsql -c 'CHECKPOINT;'`，并评估是否可以安全删除部分pg_xlog中的旧文件（需根据备库replay_lsn判断）。
- 【根本】优化备库存储性能：迁移备库数据至更高性能的存储设备，或排查并停止备库节点上其他占用I/O资源的非数据库进程。
- 【监控】增加对主备复制延迟（`replay_lag_bytes`）和主库WAL目录大小的监控告警，设置更低的阈值以便提前干预。
- 【后续】考虑调整`wal_keep_segments`参数（在openGauss中为`max_size_for_xlog_prune`）为更合理的值，但需理解其与高可用性的权衡。
