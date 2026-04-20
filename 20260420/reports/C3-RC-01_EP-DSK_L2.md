# 归档命令阻塞导致主库WAL目录爆满

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
  - `archive_mode` = `on`
  - `archive_command` = `/opt/scripts/archive_wal.sh %p %f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令（archive_command）配置为调用一个外部脚本，该脚本因网络或权限问题长期阻塞（如等待远程存储响应超时），导致归档进程无法完成WAL文件的归档操作，在数据库日志中留下归档失败的记录。
- **OB-037** → **OB-025**: 由于归档进程持续失败，已写满的WAL段文件（pg_xlog或pg_wal目录下）无法被成功归档并删除。主库会持续生成新的WAL文件，导致WAL目录占用的磁盘空间持续快速增长。
- **OB-025** → **OB-024**: WAL目录位于数据盘上，其空间的无限制增长最终会耗尽数据盘的空间，触发磁盘使用率告警。同时，由于WAL无法回收，也可能影响后续的checkpoint和事务提交。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data/gaussdb` 分区磁盘使用率超过95%的阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据目录下各子目录的磁盘占用情况。发现 `pg_xlog` 目录（在openGauss中为WAL日志目录）大小异常，占用了绝大部分空间。随后检查数据库日志（`pg_log`），发现大量关于归档失败的警告信息。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/data/pg_xlog/* | sort -rh | head -20
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -E "archive|ERROR|FATAL"
```

```sql
gsql -p 26000 -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%archive%';"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. `pg_xlog` 目录占用超过300GB。2. 数据库日志中频繁出现 `archive command failed with exit code 1` 和 `archived write-ahead log file ... was already archived` 的警告，时间跨度长达数天。3. `pg_stat_archiver` 视图显示 `last_failed_time` 为最近时间，`last_failed_wal` 有值，而 `last_archived_time` 停留在很久之前，`failed_count` 数值巨大。

**考虑的假设**: C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-03：检查了主要业务表的膨胀情况（使用`pg_relation_size`），增长在正常范围内，非主要原因。, C3-RC-06：检查备库复制状态（`gsql -c 'SELECT * FROM pg_stat_replication;'`），复制流正常，`replay_lag` 很小，排除因备库延迟导致主库WAL堆积。

### 根因确认 [T+25m]

DBA手动执行归档命令进行测试，发现命令长时间无响应。检查归档脚本 `/opt/scripts/archive_wal.sh`，发现其逻辑是将WAL文件通过scp传输到远程备份服务器。进一步检查发现，由于网络策略变更，主节点到备份服务器的特定端口通信被阻断，导致scp命令一直处于等待连接超时的状态，进程并未退出，形成了长期阻塞。数据库的归档进程（archiver）在调用该命令后，会一直等待其结束，由于命令未返回，后续的WAL文件也无法被处理，造成积压。

**确认根因**: C3-RC-01
**证据**: 1. 在操作系统层面通过 `ps aux | grep archive_wal` 发现存在多个几天前启动的 `/opt/scripts/archive_wal.sh` 进程，状态为 `S`（休眠）。2. 使用 `strace -p <pid>` 跟踪其中一个进程，显示其卡在 `connect()` 系统调用上。3. 结合 `pg_stat_archiver` 中 `last_archived_time` 长时间未更新和 `failed_count` 增长，确认归档进程因外部命令阻塞而完全停滞。

### 修复措施

1. 临时清理：首先，在确认备库同步正常后，修改 `archive_command` 为一个简单的成功返回命令（如 `‘/bin/true’`），并执行 `gs_ctl checkpoint` 强制创建检查点，触发数据库尝试清理旧的WAL日志。观察 `pg_xlog` 目录空间释放。2. 修复根本问题：协调网络团队修复主节点到备份服务器的网络连通性。3. 恢复归档：将 `archive_command` 修改回正确的脚本，但增加超时和重试机制，例如使用 `timeout` 命令包装。4. 监控加固：将 `pg_stat_archiver` 的监控指标（如 `last_archived_time` 延迟、`failed_count`）纳入监控告警体系。

**修复操作**:

- gsql -p 26000 -d postgres -c "ALTER SYSTEM SET archive_command TO '/bin/true';"
- gs_ctl reload -D /data/gaussdb/data
- gs_ctl checkpoint -D /data/gaussdb/data
- 修复网络策略并测试连通性
- gsql -p 26000 -d postgres -c "ALTER SYSTEM SET archive_command TO 'timeout 30 /opt/scripts/archive_wal.sh %p %f';"
- gs_ctl reload -D /data/gaussdb/data
