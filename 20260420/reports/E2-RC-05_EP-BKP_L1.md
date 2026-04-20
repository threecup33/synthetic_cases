# 归档失败导致物理备份中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_level` = `hot_standby`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 配置的归档命令（archive_command）因目标存储空间不足或权限问题而持续执行失败，导致WAL日志无法从pg_xlog目录成功归档到指定位置。
- **OB-037** → **OB-050**: gs_basebackup执行物理备份时，需要依赖已归档的WAL日志来保证备份的一致性。由于归档失败，备份进程无法获取所需的WAL段，导致备份流程中断并返回非0的失败退出码。

## 诊断过程

### 告警触发 [T+0m]

夜间例行物理备份任务失败告警。运维平台显示执行 gs_basebackup 的脚本返回退出码 1，备份日志文件大小异常小。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主库节点，检查备份脚本日志和数据库日志。首先确认备份命令本身语法无误，然后查看数据库近期错误日志。

**观察到的现象**: OB-037

**执行的命令**:

```sql
tail -100 /var/log/gaussdb/pg_log/postgresql-$(date +%Y-%m-%d).log
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 数据库日志中频繁出现 'archive command failed with exit code 1' 错误。查询 pg_stat_archiver 视图显示 last_failed_time 为最近时间，last_failed_wal 有值，而 last_archived_wal 的LSN远远落后于 current_wal_lsn，表明归档已停滞。

**考虑的假设**: E2-RC-01, E2-RC-03, E2-RC-05
**排除的假设**: E2-RC-01 (备份目标路径磁盘空间不足)：检查备份脚本指定的本地目标路径，磁盘空间充足。, E2-RC-03 (备份工具配置错误)：使用相同命令和参数手动执行 gs_basebackup，错误信息指向WAL归档问题，而非命令本身。

### 根因确认 [T+15m]

深入调查归档命令失败的具体原因。检查归档目标目录的状态。

**确认根因**: E2-RC-05
**证据**: 执行归档命令手动测试：`cp $PGDATA/pg_xlog/0000000100000001000000A2 /archive/`，命令失败，提示 'No space left on device'。检查归档目录 `/archive` 所在文件系统，使用 `df -h` 发现其使用率为100%。确认根因为归档存储空间耗尽，导致 archive_command 持续失败，进而使得依赖完整归档链的 gs_basebackup 无法完成。

### 修复措施

清理归档目录过期文件，并设置归档保留策略，最后重跑备份。

**修复操作**:

- 清理 `/archive` 目录中超过保留策略的旧WAL日志文件。
- 调整文件系统或挂载新存储，确保归档路径有充足空间。
- 手动执行归档命令测试成功：`cp $PGDATA/pg_xlog/0000000100000001000000A2 /archive/`。
- 观察 pg_stat_archiver 视图，确认 last_archived_wal 开始推进。
- 重新执行 gs_basebackup 命令，备份成功完成。
