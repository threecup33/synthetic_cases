# 归档命令失败导致WAL目录撑满，引发主DN崩溃与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `/opt/scripts/archive_wal.sh %p %f`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中配置的远程存储挂载点失效，导致数据库后台归档进程（archiver）在尝试执行 `archive_command` 时持续失败，返回非零退出码，此失败状态被记录在数据库日志中。
- **OB-037** → **OB-025**: 归档命令持续失败导致已写满的WAL日志文件（segment）无法被成功移出 `pg_xlog`（或 `pg_wal`）目录。数据库无法回收这些旧WAL文件，同时新事务持续产生新WAL日志，导致WAL目录占用的磁盘空间持续快速增长。
- **OB-025** → **OB-041**: WAL目录所在的文件系统被完全写满（100%使用率）。数据库主DN进程尝试写入新的WAL日志或检查点文件时，因磁盘无可用空间而失败，触发PANIC级别错误，导致主DN进程异常退出。在分布式集群中，主DN的异常退出被CM（Cluster Manager）检测到，由于无法在备DN上完成自动故障切换（例如备DN同步落后），集群整体进入不可用状态，所有CN节点无法提供数据服务。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产集群状态为“不可用”。通过CM管理界面查看，发现其中一个数据分片（Shard）的主DN状态为“Down”，其对应的备DN状态为“Standby”，但未成功升主。连接该分片所属的CN节点执行简单查询，均返回连接失败或超时错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

1. 首先通过cm_ctl检查集群状态，确认故障点。
2. 登录故障主DN所在主机，检查数据库进程与日志。
3. 检查系统资源，发现磁盘空间异常。
4. 追溯WAL归档状态。

**观察到的现象**: OB-037, OB-025, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
cat /gaussdb/data/dn1/postgresql.conf | grep -E 'archive|wal'
```

**关键发现**: 1. `cm_ctl` 显示分片1的主DN（node_id=1）状态为“down”。
2. 数据库日志末尾显示大量 `‘archive command failed with exit code 1’` 警告，最后出现 `‘could not write to file ‘pg_xlog/...’: No space left on device’` 的PANIC错误，随后进程终止。
3. `df` 命令显示 `/gaussdb/data` 挂载点使用率为100%。
4. `du` 命令显示 `pg_xlog` 目录大小超过500GB，远超正常范围。
5. `pg_stat_archiver` 视图显示 `last_failed_time` 为最近时间，`last_failed_wal` 有值，而 `last_archived_wal` 时间戳远早于当前时间，表明归档已长时间未成功。

**考虑的假设**: E1-RC-03, C3-RC-01
**排除的假设**: E1-RC-03 (大事务致WAL日志量突增)：检查 `pg_current_xlog_location` 与日志产生速率，未发现异常激增。业务方也确认无超大事务运行。, C3-RC-01 (归档进程长期阻塞致WAL无法释放)：日志显示归档进程在活动并尝试执行命令，但命令本身执行失败，并非进程阻塞。根本原因是命令失败，而非进程被阻塞。

### 根因确认 [T+25m]

手动测试归档命令，定位命令失败的具体原因。

**确认根因**: E1-RC-04
**证据**: 执行 `sudo -u gaussdb /opt/scripts/archive_wal.sh dummy_path dummy_file` 命令，返回错误‘mount point /archive_nfs not found’。检查发现，用于归档的远程NFS存储 `/archive_nfs` 因网络存储设备维护而被卸载，但数据库配置未更新。`archive_command` 脚本中未对挂载点状态做健壮性检查，直接操作，导致命令持续失败。`pg_stat_archiver` 中持续的失败记录与此吻合。

### 修复措施

1. 紧急清理磁盘空间（移动部分历史WAL文件至临时位置，风险高）。
2. 修复归档存储访问。
3. 重启主DN，恢复集群。
4. 长期优化。

**修复操作**:

- 在确保有备份的前提下，从 `/gaussdb/data/dn1/pg_xlog` 目录中，将已归档确认的旧WAL文件（根据 `pg_controldata` 中的 `Latest checkpoint's REDO location` 判断）移动到其他文件系统，释放约60%空间。
- 联系存储团队恢复NFS挂载，并测试 `archive_command` 脚本可成功执行。
- 使用 `cm_ctl start -n 1` 启动原主DN。观察日志，归档进程开始正常工作，逐步清理积压的WAL文件。
- CM检测到主DN恢复，自动将其重新设为主节点，集群状态恢复为‘可用’。
- 后续优化：在归档脚本中添加挂载点检查与告警；设置 `wal_keep_segments` 和 `max_size_for_xlog_prune` 作为安全网；加强归档目标存储的监控。
