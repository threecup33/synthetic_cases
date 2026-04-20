# 因归档存储故障导致WAL积压并引发主备延迟的备份失败案例

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_command` = `'scp %p backup_server:/archive_path/%f'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档命令配置的远程存储挂载点失效（NFS服务端故障），导致归档进程（archiver）在执行归档脚本时持续失败，无法将已写满的WAL段文件（segment）移动到归档目录。
- **OB-037** → **OB-025**: 归档进程持续失败，使得pg_xlog（或pg_wal）目录下的旧WAL文件无法被清理。同时，主库持续产生新的WAL日志，导致WAL目录占用的磁盘空间持续快速增长，目录大小远超正常水平。
- **OB-025** → **OB-034**: WAL目录空间不足触发了数据库内部的保护机制，为了防止WAL目录被完全填满导致数据库宕机，主库会主动降低或暂停向备库发送WAL日志（wal sender进程），优先保证本地事务的持久性，从而导致备库的replay_lsn严重落后于主库的sent_lsn，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过10分钟，且延迟曲线无收敛趋势。同时收到备份任务失败的告警，提示备份进程异常退出。

**观察到的现象**: OB-034, OB-050

### 排查过程 [T+5m]

DBA首先登录备库，通过gsql连接数据库，查询复制状态。发现sent_lsn与replay_lsn差距巨大且持续扩大。检查主库的WAL发送进程状态。随后检查主库的WAL目录和归档状态。

**观察到的现象**: OB-037, OB-025, OB-050

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
ls -lh /gaussdb/data/db1/pg_xlog | head -20
```

```sql
tail -50 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E "archive|ERROR"
```

**关键发现**: 1. pg_stat_archiver视图显示last_failed_time为当前时间，last_failed_wal文件有记录，表明归档最近一次执行失败。2. pg_xlog目录大小已超过200GB，远超wal_keep_segments配置应保留的大小，且目录中存在大量早应被归档清理的旧WAL文件（如0000000100000001000000F0）。3. 数据库日志中存在大量类似'archive command failed with exit code 1'和'could not archive file \"pg_xlog/...\": No such file or directory'的错误。4. 备份日志显示，gs_basebackup进程在尝试收集必要的WAL文件时超时失败。

**考虑的假设**: E2-RC-04, E1-RC-01
**排除的假设**: E2-RC-04: 怀疑网络中断导致备份失败和复制延迟。但检查发现主备间网络连通性正常，备库的wal receiver进程状态为streaming，排除主备网络中断。, E1-RC-01: 怀疑网络带宽不足导致同步延迟。但检查网络监控，主备间带宽使用率正常，且延迟是突然飙升而非缓慢增长，不符合带宽持续不足的特征。

### 根因确认 [T+20m]

进一步测试归档命令，并检查归档目标存储。

**确认根因**: E2-RC-05
**证据**: 手动在操作系统层面执行归档命令（如 `scp /gaussdb/data/db1/pg_xlog/0000000100000001000000F0 backup_server:/archive_path/`），命令失败，提示'Connection refused'。检查备份服务器，发现NFS服务异常停止，导致挂载到主库的归档目录不可用。这正是archive_command配置的远程存储路径。由于归档长期失败，WAL文件无法清理，最终因磁盘空间压力影响了主备复制，并导致依赖完整WAL链的gs_basebackup备份失败。

### 修复措施

恢复归档存储，清理积压WAL，重启归档进程。

**修复操作**:

- 在备份服务器上恢复NFS服务，确保归档目录可访问。
- 在主库上，手动执行归档命令测试：`archive_command` 中的命令。
- 观察pg_stat_archiver视图，确认last_archived_wal开始推进，last_failed_time不再更新。
- 数据库会自动清理已归档的旧WAL文件，pg_xlog目录大小逐渐恢复正常。
- 主备复制延迟开始下降并最终恢复正常。
- 重新执行gs_basebackup备份任务，成功完成。
- 优化监控，增加对归档成功率和WAL目录大小的监控告警。
