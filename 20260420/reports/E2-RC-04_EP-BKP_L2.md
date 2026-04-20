# 远程备份因网络闪断导致gs_basebackup异常退出

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-04** → **OB-035**: 在远程备份过程中，gs_basebackup 工具需要与主库建立流复制连接以获取数据。网络中断导致此连接（由 WAL sender 进程处理）异常断开，备份进程无法继续接收数据流。
- **OB-035** → **OB-053**: 由于 WAL sender 进程断开，gs_basebackup 进程在传输中途被强制终止，无法完成完整的数据文件拷贝，导致生成的备份文件不完整，文件大小远小于预期或为空。
- **OB-053** → **OB-050**: gs_basebackup 进程检测到数据流异常中断，无法生成有效的备份文件，因此以非零退出码（例如 1）异常退出，表示备份任务失败。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到备份任务失败告警。查看备份脚本日志，发现执行远程备份的 gs_basebackup 命令返回了非零退出码 1，备份任务中断。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录到执行备份任务的管理节点，检查备份日志和生成的备份文件。首先检查备份目标路径的磁盘空间和权限，然后检查备份文件本身。

**观察到的现象**: OB-053

**执行的命令**:

```sql
ls -lh /backup/remote_backup_$(date +%Y%m%d).tar
```

```sql
tail -20 /var/log/backup/backup_$(date +%Y%m%d).log
```

**关键发现**: 备份文件 `/backup/remote_backup_20231027.tar` 大小仅为 12KB，远小于正常备份（通常为数十GB）。备份日志最后几行显示 'gs_basebackup: could not receive data from WAL stream: Connection reset by peer'。

**考虑的假设**: E2-RC-01, E2-RC-03, E2-RC-04
**排除的假设**: E2-RC-01（备份目标路径磁盘空间不足）：检查备份路径所在磁盘，使用率仅为 45%，空间充足。, E2-RC-03（备份工具配置错误）：检查备份命令参数，gs_basebackup -h primary_host -p 15400 -D /backup/remote_backup_$(date +%Y%m%d) -Ft -z，语法和路径正确，且之前成功运行过相同命令。

### 根因确认 [T+15m]

怀疑是网络问题导致备份连接中断。登录到主库节点，检查备份时间段内的数据库日志，特别是与流复制相关的进程状态。

**确认根因**: E2-RC-04
**证据**: 在主库的 pg_log 日志中，发现与备份失败时间点匹配的以下日志条目：'LOG: could not send data to client: Broken pipe' 和 'LOG: terminating walsender process due to replication timeout'。这表明在备份过程中，主库的 WAL sender 进程因网络问题（连接被重置或超时）而断开，直接导致了 gs_basebackup 进程的异常终止。进一步检查网络设备日志，确认在对应时间段内，管理节点与主库节点之间的网络链路存在短暂的丢包和重连。

### 修复措施

修复网络链路稳定性，并优化备份策略以增强容错能力。

**修复操作**:

- 联系网络团队，修复管理节点与数据库主节点之间不稳定的网络链路。
- 在备份脚本中增加重试机制，当 gs_basebackup 因网络错误失败时，自动重试最多 3 次。
- 考虑在业务低峰期进行备份，并监控备份期间的网络质量。
