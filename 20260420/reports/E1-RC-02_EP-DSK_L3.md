# 备库磁盘I/O瓶颈引发连锁反应致主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `archive_mode` = `on`
  - `archive_command` = `'cp %p /archive/%f'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库磁盘I/O性能差，导致WAL日志回放速度远低于主库发送速度，sent_lsn与replay_lsn差距持续拉大，复制延迟升高。
- **OB-034** → **OB-025**: 由于备库回放慢，主库需要保留更多的WAL日志文件以备备库同步，无法及时清理pg_xlog目录下的旧WAL文件，导致WAL目录占用空间持续增长。
- **OB-025** → **OB-037**: WAL目录空间持续增长，最终占满归档目标目录所在的同一块磁盘，导致归档进程执行归档命令时因目标磁盘无可用空间而失败。
- **OB-037** → **OB-006**: 归档失败后，主库的autovacuum进程无法清理旧的WAL段，进而阻塞了部分需要清理死元组以更新统计信息的autovacuum操作，导致部分表的统计信息无法及时更新，严重滞后。
- **OB-006** → **OB-024**: 统计信息滞后导致优化器对表大小的估算严重偏差，一个本应使用索引的批量更新查询错误地选择了全表扫描，产生了远超预期的临时文件和WAL日志，瞬间写满数据盘剩余空间，触发磁盘使用率告警。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用 `gsql -d postgres -p 5432 -c "SELECT sender_sent_location, receiver_replay_location, sync_percent FROM pg_stat_get_wal_senders();"` 在主库查询，发现sent_lsn增长正常，且备库replay_lsn也在缓慢增长，说明WAL日志已成功传输到备库。同时，使用 `sar -n DEV 1 5` 监控主备间网络流量，发现带宽利用率仅为30%，远未达到瓶颈，排除了网络带宽不足导致延迟的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发主库（Primary）数据目录所在磁盘使用率超过95%的告警。DBA登录主库节点确认，`df -h` 显示 `/gaussdb/data` 挂载点使用率已达98%。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA首先检查空间占用最大的目录。使用 `du -sh /gaussdb/data/* | sort -rh | head -10` 发现 `pg_xlog` 目录异常巨大，超过200GB。同时，检查 `pg_log` 发现大量归档失败的日志。使用 `gsql` 连接数据库，查询复制状态和归档状态。

**观察到的现象**: OB-025, OB-034, OB-037

**执行的命令**:

```sql
du -sh /gaussdb/data/* | sort -rh | head -10
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log
```

```sql
gsql -d postgres -p 5432 -c "SELECT sender_sent_location, receiver_replay_location, sync_percent FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour';"
```

```sql
sar -n DEV 1 5
```

**关键发现**: 1. `pg_xlog` 目录异常膨胀。2. `pg_stat_get_wal_senders` 显示备库replay_lsn严重落后于主库sent_lsn，延迟达数GB。3. `pg_stat_archiver` 显示最近1小时归档频繁失败，失败原因为“No space left on device”。4. 主备间网络带宽充足。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-01
**排除的假设**: E1-RC-01 — 网络带宽测试显示充足，排除。, C3-RC-01 — 归档失败是结果，不是WAL积压的初始原因，且检查发现归档目标盘与数据盘是同一块盘，空间已满。

### 根因确认 [T+45m]

DBA登录备库进行深入排查。检查备库的I/O状况和回放进程。发现一个关键现象：在备库执行大量I/O密集型查询时，回放延迟会急剧增加。

**确认根因**: E1-RC-02
**证据**: 在备库执行 `iostat -x 1`，发现 `sdb` 磁盘（数据盘）的 `%util` 持续接近100%，`await` 高达数百毫秒。同时，使用 `gsql` 在备库查询 `SELECT pg_current_xlog_replay_location(), pg_last_xlog_replay_location();` 并观察一段时间，发现回放位置增长极其缓慢。结合主库WAL发送正常，确认根本原因是备库磁盘I/O性能严重不足，无法及时消化主库发送的WAL日志，导致主库WAL堆积并最终引发空间问题。进一步调查发现，该备库虚拟机被分配了低性能的云盘，且与其它非数据库应用共享，在业务高峰时段I/O争抢严重。

### 修复措施

采取临时和长期措施解决。

**修复操作**:

- 临时措施：1. 紧急清理主库 `/archive/` 目录下的部分历史备份文件，释放磁盘空间。2. 在备库暂时停止一个非关键的批处理任务，减轻I/O压力。3. 手动执行 `gs_basebackup` 从主库拉取一个新的基础备份到新磁盘，准备重建备库。
- 长期措施：1. 为备库申请并挂载高性能的独立云盘，将数据目录迁移至此盘。2. 调整主库 `wal_keep_segments` 为一个更合理的值。3. 将归档目录配置到与数据盘独立的存储上。4. 优化备库上的非数据库负载，确保数据库回放进程的I/O优先级。
