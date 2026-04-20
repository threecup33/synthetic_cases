# gs_basebackup路径配置错误引发归档失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `gs_basebackup -D /backup/gaussdb/archivedir -h ${primary_ip} -p ${primary_port} -U ${repl_user} -W ${password} -F tar -X stream -v -P 2>&1`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-03** → **OB-037**: gs_basebackup 命令中指定的远程备份路径格式错误（缺少必要的协议前缀），导致归档进程尝试执行备份时，因无法识别目标路径而执行失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已生成的 WAL 日志文件无法被成功归档并清理，WAL 文件在主库 pg_xlog 目录下不断累积，目录大小异常增长。
- **OB-037** → **OB-050**: gs_basebackup 进程因配置错误（路径格式错误）而无法正常启动或启动后立即失败，进程退出码为非 0 值。
- **OB-050** → **OB-053**: 备份进程因配置错误提前退出，未能完成数据文件的复制，导致生成的备份文件（如 base.tar.gz）大小远小于预期或为空文件。
- **OB-025** → **OB-034**: WAL 目录空间持续被旧日志占用，当需要写入新 WAL 时，I/O 性能可能受到影响。更重要的是，备库需要应用这些 WAL 来追赶主库，主库 WAL 发送进程（WAL sender）需要读取并传输这些积压的 WAL 文件，处理延迟增加，导致备库 replay_lsn 落后于主库 sent_lsn 的差距持续扩大，表现为复制延迟持续升高。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-025, OB-034
- 排除证据: DBA 登录备份目标服务器，使用 `df -h` 检查挂载点 `/backup/gaussdb` 的剩余空间，发现仍有超过 1TB 的可用空间，远大于数据库总大小。同时，检查备份日志未发现明确的 'No space left on device' 错误。因此排除了磁盘空间不足的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过 30 分钟，并且延迟曲线无收敛趋势。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA 首先连接到主库，检查复制状态和系统资源。发现 WAL 发送进程状态正常，但备库的接收和应用位置明显落后。同时注意到主库的 WAL 目录（pg_xlog）占用空间异常大。

**观察到的现象**: OB-034, OB-025, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour';"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
ls -lht /gaussdb/data/db1/pg_xlog/ | head -20
```

**关键发现**: 1. pg_stat_replication 显示备库 replay_lsn 严重落后于 sent_lsn。2. pg_stat_archiver 显示 last_failed_count 在最近一小时内持续增加，last_failed_wal 和 last_failed_time 有值，表明归档命令执行失败。3. pg_xlog 目录大小已超过 200GB，且存在大量未被清理的旧 WAL 文件。

**考虑的假设**: E2-RC-01, E2-RC-03, E1-RC-01
**排除的假设**: E2-RC-01：通过检查备份目标服务器磁盘空间，确认空间充足。, E1-RC-01：检查主备网络带宽使用率（sar -n DEV）正常，未达到上限。

### 根因确认 [T+25m]

DBA 开始排查归档命令失败的具体原因。检查归档命令配置，并尝试手动执行以观察错误信息。

**确认根因**: E2-RC-03
**证据**: 手动执行配置的 archive_command 命令（替换变量后）：`gs_basebackup -D /backup/gaussdb/archivedir -h 192.168.1.10 -p 26000 -U repl_user -W xxx -F tar -X stream -v -P`。命令立即失败，错误信息为：`gs_basebackup: could not identify the remote backup path format`。检查 postgresql.conf 中的 archive_command 配置，发现 `-D` 参数指定的路径 `/backup/gaussdb/archivedir` 是一个本地路径，但命令是在主库上执行，意图备份到远程服务器。正确的远程路径格式应为 `-D 'gsfs://backup_server/backup/gaussdb/archivedir'` 或使用其他远程协议。此配置错误导致归档命令无法执行。同时，检查备份目录，发现最近生成的备份文件大小异常小（仅几KB），且备份日志中记录了进程退出码为 1（OB-050）。

### 修复措施

修正归档命令配置，并清理积压的 WAL 日志。

**修复操作**:

- 1. 停止可能正在运行的错误备份进程。
- 2. 编辑主库 postgresql.conf，将 archive_command 中的 `-D /backup/gaussdb/archivedir` 修正为正确的远程路径格式，例如 `-D 'gsfs://backup_server/backup/gaussdb/archivedir'`。
- 3. 执行 `gs_ctl reload` 使配置生效。
- 4. 观察 pg_stat_archiver，确认归档命令开始成功执行，last_failed_count 不再增加。
- 5. 在确认归档恢复正常后，根据 WAL 保留策略（wal_keep_segments），手动清理主库 pg_xlog 目录中过于陈旧的、已被成功归档的 WAL 文件，释放磁盘空间。
- 6. 监控复制延迟，确认延迟逐渐降低并恢复正常。
