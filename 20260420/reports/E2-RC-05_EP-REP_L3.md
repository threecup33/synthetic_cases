# 因WAL归档失败连锁导致备份异常与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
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
  - `archive_command` = `/home/omm/scripts/archive_wal.sh %p %f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档命令配置错误（如脚本权限不足或目标路径不可写），导致WAL日志无法被成功归档，归档进程持续报错。
- **OB-037** → **OB-025**: 归档失败导致旧的WAL日志文件无法被清理，WAL目录（pg_xlog）下的文件持续累积，占用空间不断增长。
- **OB-025** → **OB-053**: 当使用gs_basebackup进行物理备份时，备份进程需要读取所有WAL文件以确保备份的一致性。由于WAL目录异常增长，备份进程在尝试读取或处理这些文件时可能遇到问题，导致生成的备份文件不完整或大小异常。
- **OB-053** → **OB-050**: 备份文件生成异常（如过小）导致备份进程无法正常完成，最终以非零退出码（如1）退出，表示备份失败。
- **OB-050** → **OB-034**: 备份进程失败后，可能触发了数据库内部的状态异常或资源争用，间接影响了主库WAL发送进程（WAL sender）的稳定性或效率，导致发送给备库的WAL日志流出现延迟，表现为复制延迟持续升高。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-024, OB-053
- 排除证据: DBA检查了备份目标路径的磁盘空间，使用命令 `df -h /path/to/backup` 发现剩余空间充足（>500GB）。同时，检查归档目标路径（与备份路径不同）也发现空间充足。因此，排除了磁盘空间不足导致备份失败和WAL归档失败的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，主备数据库间的复制延迟持续升高，已超过10分钟。同时，夜间定时备份任务失败告警也一并触发。

**观察到的现象**: OB-034, OB-050

### 排查过程 [T+15m]

DBA首先登录主库，检查复制状态和备份日志。
1. 使用gsql检查主备延迟：`SELECT sender_sent_location, receiver_replay_location FROM pg_stat_get_wal_senders();` 发现sent_lsn与replay_lsn差距巨大且持续扩大。
2. 查看备份日志 `/var/log/gaussdb/gs_basebackup-xxx.log`，发现备份进程在运行一段时间后异常退出，退出码为1，日志末尾提示“WAL segment file ... could not be archived”。
3. 初步怀疑是备份目标磁盘满导致。

**观察到的现象**: OB-034, OB-050, OB-053

**执行的命令**:

```sql
gsql -d postgres -c "SELECT sender_sent_location, receiver_replay_location FROM pg_stat_get_wal_senders();"
```

```sql
cat /var/log/gaussdb/gs_basebackup-20240515.log
```

```sql
df -h /backup
```

**关键发现**: 主备延迟确实存在。备份日志显示与WAL归档相关错误。备份目标路径 `/backup` 磁盘使用率仅65%，空间充足。

**考虑的假设**: E2-RC-01
**排除的假设**: E2-RC-01 (备份目标路径磁盘空间不足)，因检查发现备份路径空间充足。

### 根因确认 [T+40m]

排除磁盘空间问题后，DBA将排查重点转向WAL归档。
1. 检查WAL目录大小：`du -sh /gaussdb/data/db1/pg_xlog`，发现其大小异常，远超正常范围。
2. 检查数据库日志（pg_log）：`grep -i 'archive' /gaussdb/data/db1/pg_log/postgresql-2024-05-15_*.log`，发现大量“archive command failed”错误，具体错误为归档脚本执行权限被拒绝（Permission denied）。
3. 检查归档脚本：`ls -l /home/omm/scripts/archive_wal.sh`，发现脚本的属主和权限近期被误修改，导致运行数据库的omm用户无法执行。
4. 由此确认，归档命令因权限问题持续失败，导致WAL堆积，进而影响了依赖WAL一致性的gs_basebackup备份进程，备份失败可能引发了内部资源状态异常，间接加剧了主备延迟。

**确认根因**: E2-RC-05
**证据**: 1. 数据库日志中持续存在“archive command failed with exit code 1”和“Permission denied”错误。2. WAL目录（pg_xlog）大小异常膨胀。3. 归档脚本 `/home/omm/scripts/archive_wal.sh` 的权限为`-rw-r--r--`，缺少执行权限(x)。

### 修复措施

修复归档脚本权限，手动清理积压的WAL日志（在确认归档成功后），重新发起备份。

**修复操作**:

- chmod 750 /home/omm/scripts/archive_wal.sh
- 以omm用户手动执行归档脚本测试：`/home/omm/scripts/archive_wal.sh dummy dummy` 确认成功
- 执行 `gs_basebackup -D /backup/new_full_backup -h 127.0.0.1 -p 5432` 进行一次性完整备份
- 监控主备延迟，观察其逐渐恢复正常
