# 归档进程阻塞导致主备复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /nfs_archive/%f`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令被配置为将WAL文件复制到远程NFS共享目录，但由于网络不稳定或NFS服务器端问题，归档进程（archiver）在尝试执行归档命令时长时间阻塞，无法完成文件复制，导致归档状态持续为失败。
- **OB-037** → **OB-034**: 由于归档命令持续失败，主库无法回收已写入的WAL日志文件（pg_xlog目录）。主库必须保留所有未归档的WAL文件以备后续归档。当WAL目录空间被占满后，主库无法写入新的WAL记录，这直接阻塞了所有数据修改操作（DML/DDL），进而导致主库无法向备库发送新的WAL数据，备库的replay_lsn停滞不前，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）在过去30分钟内从几秒持续增长至超过1小时，并且仍在上升。同时，告警显示主库WAL目录（pg_xlog）使用率超过95%。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制状态和WAL目录情况。

**观察到的现象**: OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
ls -l /gaussdb/data/db1/pg_xlog | wc -l
```

```sql
tail -20 /gaussdb/data/db1/pg_log/postgresql-*.log
```

**关键发现**: 1. pg_stat_replication显示备库的replay_lsn远落后于sent_lsn，且sent_lsn在最近几分钟内没有变化。2. pg_stat_archiver显示last_failed_wal和last_failed_time为最近时间，last_archived_time是很久之前，表明归档已长时间失败。3. WAL目录占用巨大，文件数量远超wal_keep_segments配置。4. 数据库日志中频繁出现“WARNING: archive command failed with exit code 1”、“WARNING: archiving write-ahead log file "XXXXXXXXXX" failed too many times, will try again later”等错误。

**考虑的假设**: C3-RC-06, E1-RC-01
**排除的假设**: C3-RC-06：主备复制延迟致主库保留WAL无法回收。此RC是结果而非原因，当前问题是归档失败在先。E1-RC-01：网络带宽不足致同步延迟。检查网络带宽使用正常，且备库I/O无瓶颈，延迟根源在于主库停止发送WAL。

### 根因确认 [T+25m]

进一步排查归档命令失败的具体原因。尝试手动执行归档命令，并检查归档目标。

**确认根因**: C3-RC-01
**证据**: 1. 手动执行归档命令 `cp /gaussdb/data/db1/pg_xlog/某个WAL文件 /nfs_archive/` 发现命令卡住无响应。2. 检查NFS挂载点 `/nfs_archive`，使用 `df -h` 显示空间充足，但使用 `ls -l` 或 `touch test` 命令同样卡住。3. 联系存储团队确认，NFS服务器端因维护操作出现服务异常，导致客户端I/O挂起。归档进程因执行挂起的cp命令而长期阻塞，无法完成归档任务，连锁引发WAL堆积和复制中断。

### 修复措施

修复NFS服务，临时调整归档配置，清理积压WAL。

**修复操作**:

- 协调存储团队紧急恢复NFS服务器正常服务。
- NFS恢复后，观察pg_stat_archiver状态，确认归档进程开始工作，last_archived_time更新。
- 监控WAL目录文件数量开始下降，pg_stat_replication显示sent_lsn开始向前推进，复制延迟逐渐减少。
- 为避免类似问题，将archive_command修改为包含超时机制的脚本，例如：`timeout 30 cp %p /nfs_archive/%f`，并在归档失败时告警。
- 考虑增加本地归档作为冗余。
