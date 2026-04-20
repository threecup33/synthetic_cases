# 主库临时文件堆积致磁盘满，引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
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
  - `data_directory` = `/gaussdb/data/dn1`
  - `wal_log_directory` = `/gaussdb/data/dn1/pg_xlog`
  - `temp_tablespaces` = `pg_default`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 数据库服务器上 `/tmp` 或 `pg_tblspc` 下的临时文件（如排序、Hash溢出产生的文件）未被操作系统或数据库进程及时清理，持续占用磁盘空间，导致数据盘使用率超过90%的告警阈值。
- **OB-024** → **OB-034**: 主库数据盘空间不足，导致WAL日志写入速度变慢，WAL sender进程向备库发送WAL日志的速率下降。同时，备库在应用WAL时也可能因磁盘I/O等待而变慢，最终表现为备库的 `replay_lsn` 持续落后于主库的 `sent_lsn`，复制延迟不断增大。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备复制延迟持续升高，延迟时间从几分钟增长到超过30分钟。同时收到备库 `replay_lag` 过高的告警通知。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录主库，首先检查复制状态。使用 gsql 连接数据库，查询主备同步的关键指标。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replication_lag FROM pg_stat_replication WHERE application_name = 'standby1';"
```

**关键发现**: 查询显示备库的 `replay_lsn` 明显落后于主库的 `sent_lsn`，延迟约35GB。WAL sender进程状态为 `streaming`，但 `sent_lsn` 的增长速度非常缓慢。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟): 检查主备节点间的网络带宽使用率（通过 `sar -n DEV 1 5`），发现带宽利用率不足30%，网络并非瓶颈。, E1-RC-03 (大事务致WAL日志量突增): 查询 `pg_stat_activity` 和 `pg_stat_xact_all_tables`，未发现长时间运行且产生大量WAL的大事务。

### 根因确认 [T+15m]

怀疑主库自身存在性能瓶颈。检查主库的系统资源，发现数据盘使用率异常高。进一步定位占用空间的文件。

**确认根因**: C3-RC-02
**证据**: 1. 执行 `df -h` 发现数据库数据目录 `/gaussdb/data` 所在分区使用率达到98%。
2. 使用 `du -sh /gaussdb/data/dn1/*` 和 `find /gaussdb/data/dn1/base -type f -name 'pgsql_tmp*' -exec ls -lh {} \; | head -20` 命令排查，发现 `/gaussdb/data/dn1/base/<OID>/pgsql_tmp*` 目录下存在大量临时文件，总大小超过200GB。这些文件的时间戳显示是过去一周内由多个会话创建的，但会话结束后文件未被清理。
3. 检查 `pg_stat_activity`，确认当前没有正在执行的需要大量临时空间的操作（如大规模排序、Hash连接）。历史临时文件堆积是根本原因。

### 修复措施

清理临时文件以释放磁盘空间，并设置定期清理任务。

**修复操作**:

- 在业务低峰期，手动清理历史临时文件：`find /gaussdb/data/dn1/base -type f -name 'pgsql_tmp*' -mtime +1 -delete`。
- 监控磁盘空间，确认使用率下降至70%。
- 观察复制延迟，`replay_lag` 在磁盘空间释放后开始快速下降，约一小时后延迟消除。
- 在操作系统层面配置 `cron` 任务，定期清理超过1天的数据库临时文件。
- 复查数据库参数，确认 `temp_tablespaces` 指向有足够空间和监控的位置，并考虑调整 `work_mem` 以减少临时文件生成。
