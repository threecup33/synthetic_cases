# 主备延迟引发WAL堆积，最终导致磁盘空间告警与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | surface |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |

### 因果边

- **C3-RC-06** → **OB-025**: 由于主备复制延迟，备库无法及时接收并应用WAL日志，导致主库的pg_xlog/pg_wal目录下已发送但未在备库确认的WAL文件无法被删除，持续累积。
- **OB-025** → **OB-024**: WAL日志文件持续累积，占用了大量磁盘空间，导致数据库所在分区的磁盘使用率快速上升并超过告警阈值。
- **OB-024** → **OB-004**: 磁盘空间紧张，导致数据库在进行写操作（如checkpoint、事务提交写WAL）时，I/O等待时间显著增加，进而影响所有需要磁盘I/O的查询响应时间。
- **OB-004** → **OB-005**: 部分涉及大量数据写入或更新的复杂查询，在磁盘I/O严重受限的情况下，执行进度极其缓慢，长时间处于running状态而无进展。
- **OB-025** → **OB-034**: WAL目录的异常增长是主备复制延迟的直接结果和可视化体现，延迟导致WAL积压，积压的WAL文件大小反过来量化了延迟的严重程度。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: 检查归档状态：使用 `gsql -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_archived_time` 与当前时间接近，`failed_count` 为0，且归档目录文件正常增长。同时检查 `postgresql.conf` 中 `archive_mode` 和 `archive_command` 配置正确，归档进程日志无报错。这表明WAL文件已成功归档，磁盘满并非由归档失败引起。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主备复制延迟持续超过5分钟，且延迟量（sent_lsn - replay_lsn）仍在不断增大。同时，数据库服务器的磁盘使用率告警阈值（85%）被触发。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+15m]

DBA登录主库，首先检查复制状态和磁盘空间。初步怀疑是归档失败导致WAL堆积（C3-RC-01）。

**观察到的现象**: OB-034, OB-024, OB-025

**执行的命令**:

```sql
gsql -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog/
```

```sql
gsql -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -20 /gaussdb/data/pg_log/postgresql-*.log | grep -i archive
```

**关键发现**: 1. 备库状态为 `streaming`，但 `replay_lsn` 严重落后于 `sent_lsn`，延迟约500MB。2. 数据库数据目录 `/gaussdb/data` 使用率达92%。3. `pg_xlog` 目录大小高达80GB，远超正常范围。4. 归档状态正常，`last_archived_time` 为几分钟前，`failed_count` 为0。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01 — 归档状态检查显示归档进程工作正常，WAL文件已成功归档并清理，因此排除归档阻塞导致WAL堆积的可能性。

### 根因确认 [T+30m]

排除归档问题后，聚焦于复制延迟本身。登录备库检查其负载和回放状态，发现根本原因。

**执行的命令**:

```sql
ssh standby_node 'top -b -n 1 | head -20'
```

```sql
ssh standby_node 'iostat -x 1 3'
```

```sql
gsql -h standby_node -c "SELECT pg_current_xlog_replay_location(), pg_last_xlog_replay_timestamp();"
```

```sql
gsql -c "SELECT pg_xlogfile_name(sent_lsn), pg_xlogfile_name(replay_lsn) FROM pg_stat_replication;"
```

**确认根因**: C3-RC-06
**证据**: 1. 备库的CPU和I/O使用率均处于高位，`iostat` 显示 `%util` 持续在90%以上，`await` 很高。2. 备库回放位置长时间未更新。3. 结合主库查询，确认备库因I/O性能瓶颈导致WAL回放速度远低于主库产生速度。由于 `wal_keep_segments` 和 `max_size_for_xlog_prune` 的配置，主库必须保留所有未在备库应用的WAL文件，导致 `pg_xlog` 目录不断膨胀，占满磁盘。

### 修复措施

临时清理空间并解决备库性能瓶颈，长期优化备库硬件和配置。

**修复操作**:

- 在主库执行 `gsql -c 'CHECKPOINT;'` 以尝试触发一些WAL清理（但效果有限，因为延迟未解决）。
- 评估后，在业务低峰期手动清理部分更早的、已确认备库不再需要的WAL文件（需极端谨慎，确保备库可重建）。
- 优化备库存储：将备库迁移至更高性能的SSD磁盘。
- 调整备库参数：适当增加 `wal_receiver_timeout` 和 `max_standby_streaming_delay` 以容忍短暂峰值。
- 监控并优化备库上可能影响回放性能的慢查询或资源密集型操作。
