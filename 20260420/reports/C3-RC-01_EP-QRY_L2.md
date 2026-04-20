# 归档进程阻塞导致WAL目录爆满引发查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `archive_command` = `'/opt/scripts/archive_wal.sh %p %f'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令配置为调用一个外部脚本，该脚本因访问远程NFS存储超时而长时间阻塞，导致归档进程（archiver）无法完成WAL文件的归档操作，归档状态持续为失败。
- **OB-037** → **OB-025**: 由于归档进程长期失败，主库无法将已写满的WAL段文件（如0000000100000001000000F5）归档并标记为可回收。根据WAL保留策略（wal_keep_segments, replication slot），这些未归档的WAL文件必须保留在pg_xlog目录下，导致该目录空间持续增长。
- **OB-025** → **OB-004**: pg_xlog目录所在的文件系统空间使用率超过95%，接近写满。数据库在进行事务提交、checkpoint等需要写入新WAL的操作时，因磁盘空间紧张导致I/O延迟急剧升高，进而拖慢所有需要写WAL的查询和事务，表现为整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统告警显示，核心交易业务的平均响应时间从正常的50ms飙升至5秒以上，大量前端请求超时。DBA收到用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_os_runtime;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 活动会话中未发现明显的锁等待或长查询。系统CPU和内存使用率正常。但发现数据库数据目录（/gaussdb/data）所在分区的使用率高达96%。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03：检查主要业务表大小，未发现短期内异常增长。, C3-RC-05：检查pg_log目录大小，在正常范围内。

### 根因确认 [T+15m]

DBA聚焦于/gaussdb/data目录下的空间占用分析，并检查WAL归档状态。

**执行的命令**:

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
ps aux | grep archiver
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E '(archive|ERROR)'
```

**确认根因**: C3-RC-01
**证据**: 1. `du`命令显示pg_xlog目录占用超过200GB，远超正常范围（OB-025）。2. `pg_stat_archiver`视图显示last_failed_time为2小时前，last_failed_wal文件为`0000000100000001000000F5`，且failed_count持续增加（OB-037）。3. 日志中持续出现`archive command failed with exit code 1`错误。4. 进一步检查归档脚本`/opt/scripts/archive_wal.sh`，发现其内部调用`cp`命令复制到远程NFS存储，而NFS服务器因网络问题响应极慢，导致脚本进程僵住，归档进程因此被阻塞。

### 修复措施

临时清理空间并修复归档进程，长期优化归档策略。

**修复操作**:

- 紧急清理：在确认备库同步正常后，手动将部分较早的WAL文件移动到其他有空间的磁盘，并创建软链接，暂时缓解空间压力。
- 修复归档：终止阻塞的归档脚本进程，检查并修复NFS连接问题。将归档命令修改为包含超时机制（例如使用`timeout`命令）。
- 监控加固：增加对pg_xlog目录空间使用率和归档失败次数的监控告警。
