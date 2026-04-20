# 主备复制延迟引发主库WAL目录空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `0`
  - `max_size_for_xlog_prune` = `0`
  - `replication_type` = `1`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-06** → **OB-025**: 主备复制延迟导致备库的replay_lsn持续落后于主库的flush_lsn。根据GaussDB的WAL保留机制，主库必须保留所有未在备库完成回放的WAL日志文件，以防止备库需要重新同步。这些被保留的WAL日志文件持续堆积在pg_xlog目录下，导致其大小异常增长。
- **OB-025** → **OB-034**: 监控系统通过定期执行SQL查询（如`SELECT pg_xlog_location_diff(pg_current_xlog_flush_location(), replay_location) FROM pg_stat_get_wal_senders();`）来获取复制延迟。当WAL目录（pg_xlog）因日志堆积而占用大量磁盘空间时，磁盘I/O压力增大，可能进一步影响主库向备库发送WAL日志的效率，形成一个负反馈循环，使得复制延迟的数值被持续观测到升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产环境openGauss主备集群的复制延迟持续升高，已超过设定的5分钟阈值。告警信息显示延迟从几分钟前开始增长，目前已达到15分钟。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查复制状态和备库健康状况。使用gsql连接数据库，查询WAL发送进程状态和复制延迟具体数值。同时，检查系统资源使用情况。

**观察到的现象**: OB-034, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_location, write_location, flush_location, replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT pg_xlog_location_diff(pg_current_xlog_flush_location(), replay_location) AS replication_lag_bytes FROM pg_stat_get_wal_senders();"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

**关键发现**: 1. `pg_stat_get_wal_senders`视图显示备库状态为`streaming`，但`replay_location`远落后于主库的`flush_location`，延迟约15分钟。2. 主库`/gaussdb/data`分区使用率已达92%，其中`/gaussdb/data/pg_xlog`目录大小异常，占用了超过200GB空间，远超正常范围。3. 备库进程状态正常，网络连通性测试通过。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-06
**排除的假设**: E1-RC-01: 网络带宽不足。通过`iftop`和`ping`命令检查，主备间网络带宽使用率正常，延迟低，无丢包。, E1-RC-02: 备库I/O能力不足。检查备库`iostat`，发现磁盘util和await指标正常，未出现瓶颈。

### 根因确认 [T+20m]

聚焦于WAL目录异常增长的原因。检查WAL日志清理相关的配置和机制，分析为何旧WAL文件没有被自动删除。

**确认根因**: C3-RC-06
**证据**: 1. 查询主库当前最小的必需WAL日志文件：`gsql -d postgres -c "SELECT pg_xlogfile_name(redo_lsn) FROM pg_control_checkpoint();"` 得到LSN_A。2. 查询所有备库中最落后的回放点：`gsql -d postgres -c "SELECT pg_xlogfile_name(min(replay_location)) FROM pg_stat_get_wal_senders() WHERE replay_location IS NOT NULL;"` 得到LSN_B。3. 发现LSN_B对应的WAL文件比LSN_A对应的文件旧很多。这意味着，由于备库回放慢（OB-034），主库必须保留从LSN_B到当前的所有WAL文件，无法删除。`wal_keep_segments`和`max_size_for_xlog_prune`参数均为0，确认WAL保留策略完全依赖于备库的回放进度。因此，根因是主备复制延迟导致主库WAL无法回收（C3-RC-06），进而造成WAL目录膨胀（OB-025）。

### 修复措施

解决分为两步：紧急释放磁盘空间和根本解决复制延迟。

**修复操作**:

- 紧急措施：在业务低峰期，手动清理已归档且确认备库不再需要的更早的WAL日志（需谨慎评估）。或临时扩大磁盘空间。
- 根本解决：排查导致备库回放慢的具体原因。经查，是备库上有一个复杂的报表查询长时间运行，消耗大量CPU和I/O，影响了WAL回放进程。终止该慢查询后，备库回放速度恢复正常。
- 长期优化：考虑调整`wal_keep_segments`参数为一个非零值，作为安全缓冲；优化备库资源分配，确保回放进程优先级。
