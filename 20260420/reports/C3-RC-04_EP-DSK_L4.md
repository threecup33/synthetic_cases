# 磁盘空间耗尽导致业务查询变慢及备份归档失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/archive/%f`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-04** → **OB-053**: 备份脚本逻辑错误，导致备份文件生成后立即被截断或删除，但备份任务记录仍存在，后续备份任务因磁盘空间不足而失败，产生异常小的备份文件。
- **OB-053** → **OB-050**: 备份进程在尝试写入备份文件时，因磁盘空间不足导致写入失败，进程异常退出，返回非0退出码。
- **C3-RC-05** → **OB-037**: 由于日志轮转配置错误（log_rotation_size/age过大），导致pg_log目录下的日志文件无限增长，最终占满磁盘分区，使得归档命令因无法在目标目录创建临时文件而执行失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致WAL日志（pg_xlog目录）无法被成功归档并清理，WAL文件持续堆积，目录大小异常增长。
- **OB-050** → **OB-027**: 备份失败导致数据库无法进行有效的PITR（时间点恢复）检查点，数据库内部为保障数据安全，会保留更多WAL日志，同时一些内部清理进程（如vacuum）可能因空间压力而变慢，导致表空间回收不及时，数据库整体大小（pg_database_size）出现非业务性的异常增长。
- **OB-025** → **OB-027**: WAL目录（pg_xlog）是数据库存储的一部分，其异常增长直接贡献于pg_database_size的突增。
- **OB-027** → **OB-004**: 磁盘空间严重不足，导致数据库进行写操作（如插入、更新、创建临时文件）时，I/O等待时间急剧增加，甚至触发文件系统级别的延迟，从而表现为查询响应时间异常升高。
- **OB-004** → **OB-024**: 查询响应时间升高是DBA在收到磁盘使用率告警后，进行初步性能检查时最先观察到的可量化现象，它是由磁盘满这一根本问题引发的直接业务影响表象。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 使用 gsql 连接数据库，查询 `SELECT * FROM pg_stat_archiver;`，发现 `last_failed_time` 为NULL，`last_archived_wal` 和 `last_archived_time` 持续更新，表明归档进程本身正在工作且近期未失败。进一步检查归档目标目录权限和网络均正常。WAL堆积是由于目标磁盘满导致归档命令（archive_command）中的shell命令（如cp/scp）失败，而非归档后台进程被阻塞。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-004, OB-024
- 排除证据: 使用 shell 命令检查数据库数据目录下的 `base/pgsql_tmp` 目录以及系统 `/tmp` 目录，未发现异常巨大的临时文件堆积。同时，查询 `SELECT sum(temp_files) as total_temp_files, sum(temp_bytes) as total_temp_bytes FROM pg_stat_database;`，发现临时文件总大小仅为几百MB，与已占用的数百GB磁盘空间相比微不足道，排除了临时文件为主要空间占用者的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/gaussdb` 分区磁盘使用率达到98%，超过95%的告警阈值。同时，业务侧反馈部分关键查询响应时间明显变慢。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+10m]

DBA登录主节点，首先使用 `df -h` 确认 `/gaussdb` 分区使用率98%。然后进入数据目录 `/gaussdb/data/dn1`，使用 `du -sh * | sort -rh | head -10` 分析空间占用。发现 `pg_xlog` 目录和 `pg_log` 目录异常巨大，分别占用了约300GB和150GB。同时注意到 `backup` 子目录下存在大量以日期命名的子目录，总大小约200GB。初步怀疑是WAL归档失败或日志/备份未清理。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /gaussdb
```

```sql
cd /gaussdb/data/dn1 && du -sh * | sort -rh | head -10
```

**关键发现**: pg_xlog (300G), pg_log (150G), backup (200G) 是空间主要占用者。

**考虑的假设**: C3-RC-01, C3-RC-02
**排除的假设**: C3-RC-01 (通过检查pg_stat_archiver状态排除), C3-RC-02 (通过检查临时文件大小排除)

### 根因确认 [T+45m]

深入调查备份和日志目录。1) 检查备份：发现 `/gaussdb/data/dn1/backup` 目录下有超过90天的全量备份文件（.tar.gz），但备份策略要求只保留30天。查看最近的备份日志 `/gaussdb/data/dn1/pg_log/gs_backup-*.log`，发现近期备份任务频繁失败，错误信息为 'No space left on device'，且生成的备份文件大小异常（仅几KB）。2) 检查日志：查看 `postgresql.conf`，发现 `log_rotation_size = 0` 和 `log_rotation_age = 0`，这意味着日志文件不会自动轮转和清理。结合磁盘已满，归档命令 `cp %p /backup/archive/%f` 也因目标路径在 `/gaussdb` 分区而失败。

**确认根因**: C3-RC-04, C3-RC-05
**证据**: 1) 备份目录存在大量过期备份文件，且近期备份日志显示因磁盘空间不足失败（OB-050），生成异常小文件（OB-053）。2) 数据库日志配置错误导致 `pg_log` 目录无限增长（C3-RC-05），占满磁盘，进而导致归档命令失败（OB-037）。两者共同导致磁盘空间耗尽。

### 修复措施

1. 紧急清理：立即手动删除 `/gaussdb/data/dn1/backup` 目录下超过30天的历史备份文件。使用 `logrotate` 工具轮转并清理部分旧的 `pg_log` 日志文件，暂时释放空间。2. 修正配置：a) 修改备份脚本，增加备份文件定期清理逻辑（如保留最近30天）。b) 修改 `postgresql.conf`，设置合理的 `log_rotation_size` (如100MB) 和 `log_rotation_age` (如1d)。c) 将归档目录 `archive_command` 的目标路径调整到另一个独立的、空间充足的磁盘分区。3. 监控加固：将备份成功与否、日志目录大小、归档状态纳入监控。

**修复操作**:

- rm -rf /gaussdb/data/dn1/backup/backup_old_*
- logrotate -f /etc/logrotate.d/opengauss
- gs_guc reload -D /gaussdb/data/dn1 -c "log_rotation_size=100MB" -c "log_rotation_age=1d"
- 修改备份脚本清理逻辑
- 更改archive_command至新路径
