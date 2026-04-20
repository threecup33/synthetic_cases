# 备库I/O瓶颈引发主库WAL堆积致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库的磁盘I/O性能（如IOPS、吞吐量）低于主库WAL生成速率，导致WAL日志在备库回放（apply）速度慢，sent_lsn与replay_lsn之间的差距持续扩大，表现为复制延迟持续升高。
- **OB-034** → **OB-025**: 由于复制延迟持续存在，主库无法及时清理已发送但备库尚未回放完成的WAL日志（pg_xlog/pg_wal目录下的文件），这些文件会持续堆积在主库，导致WAL目录占用空间异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog/pg_wal）是数据库的关键数据目录，其空间占用是数据库总磁盘使用率的重要组成部分。WAL日志文件的异常且持续增长，最终导致数据库所在分区的磁盘使用率超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库（Primary）服务器 `/data` 分区磁盘使用率已达到 92%，超过 90% 的告警阈值。告警信息来自操作系统监控。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库节点，首先检查数据库目录占用情况。发现 `pg_xlog` 目录占用空间异常巨大。随后检查主备复制状态。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

**关键发现**: 1. `/data` 分区总容量 500G，已使用 460G。其中 `/data/gaussdb/data/db1/pg_xlog` 目录独占 180G。2. 查询 `pg_stat_replication` 显示，备库（Standby）的 `replay_lsn` 严重落后于主库的 `sent_lsn`，延迟达数GB。备库状态为 `streaming`，但 `sync_state` 为 `async`。

**考虑的假设**: E1-RC-03, E1-RC-04
**排除的假设**: E1-RC-03（大事务致WAL日志量突增）：检查 `pg_current_xlog_location()` 和 `pg_stat_activity`，未发现长时间运行的大事务，WAL生成速率平稳。, E1-RC-04（归档命令长期失败）：检查 `archive_mode` 为 `on`，查看 `pg_log` 中归档日志，近期归档命令执行成功，无失败记录。

### 根因确认 [T+30m]

DBA登录备库节点，检查备库的资源使用情况和回放进程状态。

**确认根因**: E1-RC-02
**证据**: 1. 在备库执行 `iostat -x 1`，发现 `sdb` 磁盘（数据盘）的 `%util` 持续接近 100%，`await` 指标高达 200ms 以上，表明磁盘I/O存在严重瓶颈。2. 查询备库 `dbe_perf.session_stat_activity`，发现 `pg_wal_replay` 进程状态长时间为 `active`，但回放进度缓慢。3. 结合主库观察到的持续高复制延迟（OB-034）和备库极高的磁盘I/O等待时间，确认根因为备库磁盘I/O性能不足，无法及时消化主库发送的WAL日志，导致apply lag。

### 修复措施

临时缓解磁盘空间压力，并着手解决备库I/O瓶颈。

**修复操作**:

- 1. 在主库执行 `gs_ctl checkpoint` 强制创建检查点，但效果有限，因为延迟未消除WAL仍无法清理。
- 2. 紧急联系存储/系统团队，排查备库磁盘性能下降的根本原因（后发现是底层RAID卡缓存策略错误导致写性能劣化）。
- 3. 在修复备库I/O问题期间，为避免主库磁盘被撑满，临时调高 `wal_keep_segments` 并监控空间，同时考虑在业务低峰期手动清理部分早期WAL（需评估风险）。
- 4. 备库磁盘I/O问题修复后，复制延迟逐渐降低，主库 `pg_xlog` 目录空间开始释放，磁盘使用率恢复正常。
