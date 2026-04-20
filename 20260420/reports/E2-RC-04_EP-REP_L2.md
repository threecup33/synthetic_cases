# 网络中断导致远程归档失败，进而引发WAL积压与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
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
  - `archive_command` = `scp %p backup_server:/archive_path/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-04** → **OB-037**: 数据库配置了远程归档（archive_command），将WAL日志通过scp命令传输到远程备份服务器。由于网络中断，scp命令执行失败，返回非零退出码，导致归档命令整体执行失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已切换的WAL日志文件（.xlog）无法被成功归档并删除。根据GaussDB的WAL管理机制，未归档的WAL日志会一直保留在pg_xlog目录下，导致该目录占用的磁盘空间持续快速增长。
- **OB-025** → **OB-034**: 主库的WAL发送进程（WAL Sender）需要读取并发送WAL日志给备库。由于pg_xlog目录下积累了大量的未归档WAL文件，磁盘I/O压力增大，影响了WAL Sender进程读取WAL日志的效率，导致WAL日志发送速度变慢，备库的replay_lsn与主库的sent_lsn差距持续拉大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟。同时，主库的WAL目录使用率告警被触发。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态。然后排查导致WAL积压和复制延迟的常见原因，如备库回放慢、网络带宽、归档失败等。

**观察到的现象**: OB-034, OB-025, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '10 minutes';"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
tail -n 50 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E '(archive|failed|error)'
```

**关键发现**: 1. pg_stat_replication显示备库的replay_lsn远落后于sent_lsn，且差距在扩大。2. pg_stat_archiver显示last_failed_wal和last_failed_time有值，且last_failed_time是最近时间，说明归档命令近期执行失败。3. pg_xlog目录大小已超过100GB，远超正常范围。4. 数据库日志中频繁出现 'archive command failed with exit code 1' 和 'scp: connect to host backup_server port 22: No route to host' 的错误信息。

**考虑的假设**: E1-RC-02, E1-RC-01, E2-RC-04
**排除的假设**: E1-RC-02（备库I/O能力不足）：检查备库系统监控，未发现高I/O等待或磁盘使用率瓶颈。, E1-RC-01（网络带宽不足）：检查主备间网络监控，带宽使用率正常，无丢包。延迟的根源在于主库WAL发送变慢，而非网络带宽。

### 根因确认 [T+15m]

根据日志和系统视图信息，确认根因是网络中断导致远程归档失败。

**确认根因**: E2-RC-04
**证据**: 1. 数据库日志明确显示归档命令（scp）因'No route to host'而失败。2. pg_stat_archiver视图的last_failed_time证实了归档失败。3. 手动测试到备份服务器（backup_server）的网络连通性失败（ping/ssh不通），确认是网络层问题。归档失败直接导致了WAL积压（OB-025），积压的WAL文件影响了主库WAL发送进程的I/O效率，最终表现为复制延迟（OB-034）。

### 修复措施

修复网络问题，并清理积压的WAL日志。

**修复操作**:

- 联系网络团队修复主库到备份服务器（backup_server）的网络路由。
- 网络恢复后，手动执行归档命令测试：`scp /gaussdb/data/db1/pg_xlog/某个旧文件 backup_server:/archive_path/`，确认成功。
- 观察pg_stat_archiver，确认归档恢复成功，failed计数不再增加。
- （可选）如果积压的WAL文件过多，可考虑在业务低峰期执行`pg_switch_xlog()`（或对应版本函数）并监控归档进程，或增加临时存储空间。系统会在后续检查点后自动清理已归档的WAL文件。
