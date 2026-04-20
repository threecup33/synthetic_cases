# 归档脚本失效致WAL堆积磁盘满，引发数据库内部死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 归档脚本中使用的远程存储挂载点因网络闪断或权限变更而失效，导致归档进程（archiver）在尝试执行 `archive_command` 时持续失败，返回非零退出码。
- **OB-037** → **OB-025**: 由于归档命令持续失败，数据库无法将已写满的WAL段文件（segment）移动到归档位置。根据WAL保留策略（`wal_keep_segments` 或 `max_size_for_xlog_prune`），主库必须保留这些WAL文件以备复制和恢复之用，导致 `pg_xlog`（或 `pg_wal`）目录下的文件不断累积，占用空间持续增长。
- **OB-025** → **OB-011**: WAL目录所在的磁盘分区空间被持续增长的WAL文件占满。当数据库需要写入新的WAL记录或执行检查点（checkpoint）时，因磁盘空间不足而无法创建新文件或完成必要的I/O操作，导致数据库内部进程（如backend process、checkpointer、WAL writer）在尝试获取资源时陷入等待和超时，进而引发进程间资源竞争的死锁场景，并在数据库日志（`pg_log`）中记录死锁信息。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点日志中出现大量 `deadlock detected` 错误。同时，应用侧反馈部分关键事务执行超时并失败。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

DBA登录主节点，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, wait_event_type, wait_event, state FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation, pid, mode, granted FROM pg_locks WHERE NOT granted;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -A 5 -B 5 'deadlock'
```

**关键发现**: `pg_locks` 视图显示多个后台进程在等待 `WALWriteLock` 和 `CheckpointerLock`。日志中的死锁详情指出多个进程在竞争WAL写入和缓冲区管理相关的资源，形成循环等待。初步怀疑是I/O子系统或存储问题。

**考虑的假设**: C4-RC-05, C3-RC-01
**排除的假设**: C4-RC-05: 使用 `iostat -x 1` 检查磁盘I/O，发现 `%util` 不高但 `await` 极高，且磁盘写入量很小，不符合典型硬件性能退化特征。

### 根因确认 [T+25m]

检查数据库存储空间和WAL相关状态。发现WAL目录异常巨大，且磁盘使用率100%。进一步检查归档状态。

**确认根因**: E2-RC-05
**证据**: 1. `df -h` 显示 `/gaussdb/data` 分区使用率100%。`du -sh /gaussdb/data/db1/pg_xlog` 显示该目录占用超过300GB，远超正常范围。
2. 查询 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"`，发现 `last_failed_time` 为最近时间，`last_failed_wal` 有值，且 `failed_count` 持续增长，表明归档命令长期失败。
3. 手动执行归档命令 `/opt/scripts/archive_wal.sh` 测试，返回错误“Permission denied”，检查发现归档目标NFS挂载点的权限被误修改，导致数据库运行用户无写入权限。
4. 由于归档失败，WAL文件无法被清理，堆积占满磁盘，最终导致数据库内部进程因无法分配WAL文件空间而陷入资源死锁。

### 修复措施

修复归档问题并清理磁盘空间，恢复数据库正常状态。

**修复操作**:

- 紧急清理部分非核心业务的日志文件，临时释放少量磁盘空间（约5%），使数据库恢复基本I/O能力。
- 修复NFS挂载点的目录权限，确保数据库运行用户（如 `omm`）有写权限。
- 手动触发一次成功的WAL归档：`gsql -d postgres -c 'SELECT pg_switch_xlog();'`，并观察 `pg_stat_archiver` 视图确认归档成功。
- 监控WAL目录大小，确认其开始正常下降。
- 优化归档脚本，增加失败重试和告警机制。
- 考虑调整 `wal_keep_segments` 或设置 `max_size_for_xlog_prune` 作为防护措施。
