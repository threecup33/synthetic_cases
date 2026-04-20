# gs_basebackup 参数配置错误导致物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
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
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-03** → **OB-053**: 在配置 gs_basebackup 命令时，错误地将 `--format=plain` 写成了 `--format=plain-text`。GaussDB 的 gs_basebackup 工具无法识别此无效参数，导致备份进程在初始化阶段就因参数解析错误而提前终止，仅生成一个空的备份目录结构或极小的元数据文件，备份数据主体未被写入。
- **OB-053** → **OB-050**: 由于参数错误导致备份进程在数据拷贝开始前就异常退出，进程返回非零的退出码（例如 1），表示备份任务执行失败。备份监控脚本捕获到此退出码，触发了告警。

## 诊断过程

### 告警触发 [T+0m]

夜间自动化物理备份任务失败告警。监控系统显示，执行 gs_basebackup 的脚本返回了退出码 1，备份任务状态为失败。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录到主库节点，检查备份日志和备份文件。首先查看备份脚本的日志，发现 gs_basebackup 命令执行后很快退出。然后检查备份目标目录。

**观察到的现象**: OB-053

**执行的命令**:

```sql
tail -n 20 /var/log/backup/gs_basebackup_$(date +%Y%m%d).log
```

```sql
ls -lh /backup/primary_full_$(date +%Y%m%d)/
```

```sql
du -sh /backup/primary_full_$(date +%Y%m%d)/
```

**关键发现**: 备份日志中仅有一行 'gs_basebackup: unrecognized option '--format=plain-text'' 的错误输出。备份目标目录 `/backup/primary_full_$(date +%Y%m%d)/` 已创建，但目录大小异常，仅有几KB，远小于预期（预期约500GB）。目录内仅包含 `backup_label` 等少数元文件，没有实际的表空间数据目录（如 `base/`）。

**考虑的假设**: E2-RC-01, E2-RC-02, E2-RC-03
**排除的假设**: E2-RC-01：检查备份目标路径 `/backup` 的磁盘空间，使用 `df -h /backup` 发现剩余空间超过1TB，排除了空间不足的可能。, E2-RC-02：检查当前活动事务，使用 gsql 连接数据库执行 `SELECT count(*) FROM pg_stat_activity WHERE state NOT LIKE 'idle' AND query NOT LIKE '%pg_stat_activity%';`，结果显示只有少量活跃查询，且没有运行时间超过备份窗口的长事务。同时，备份日志未出现 'waiting for access share lock' 等锁等待信息，排除了长事务阻塞。

### 根因确认 [T+15m]

根据日志中的明确错误信息，聚焦于备份命令本身的配置问题。检查自动化备份脚本中 gs_basebackup 的命令行参数。

**确认根因**: E2-RC-03
**证据**: 在备份脚本 `/opt/scripts/backup_primary.sh` 中，发现 gs_basebackup 命令行为：`gs_basebackup -D /backup/primary_full_$(date +%Y%m%d) -h 127.0.0.1 -p 5432 --format=plain-text --progress --verbose`。查阅 openGauss 5.0.0 官方文档，确认 `gs_basebackup` 的 `--format` 参数有效值为 `plain` 或 `tar`，不存在 `plain-text` 这个值。因此，根因是备份脚本中使用了无效的参数值 `--format=plain-text`，导致命令解析失败。

### 修复措施

修正备份脚本中的参数错误，并重新执行备份进行验证。

**修复操作**:

- 编辑备份脚本 `/opt/scripts/backup_primary.sh`，将 `--format=plain-text` 修正为 `--format=plain`。
- 手动执行修正后的备份命令进行测试：`gs_basebackup -D /backup/test_fix -h 127.0.0.1 -p 5432 --format=plain --progress --verbose`。
- 观察测试备份进程正常进行，备份目录大小持续增长，最终成功完成，退出码为0。
- 清理本次失败的备份空目录，并安排在下一次定时任务窗口验证自动化备份。
