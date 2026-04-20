# 备份文件未清理致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `data_directory` = `/gaussdb/data/dn1`
  - `archive_mode` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-04** → **OB-053**: 备份脚本配置了错误的备份路径，导致每次备份都生成新的备份文件，而非覆盖旧文件。同时，备份文件清理策略缺失，导致历史备份文件在磁盘上无限累积，备份目录下存在大量文件，其中部分文件因备份中断或失败而体积异常。
- **OB-053** → **OB-027**: 备份脚本在计算数据库大小时，错误地将备份文件所在目录也纳入了统计范围。当使用 pg_database_size 函数或相关工具统计数据库总大小时，由于备份目录位于数据目录的子路径下，导致统计结果包含了所有累积的备份文件，从而显示出数据库总大小（pg_database_size）异常增长。
- **OB-027** → **OB-024**: 数据库数据目录所在的磁盘分区，其空间被持续增长的备份文件（包括大量异常的小文件）所占用。由于备份文件未被清理，磁盘可用空间持续下降，最终触发磁盘使用率超过预设阈值（如90%）的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）数据目录所在磁盘分区使用率超过90%。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库节点，首先检查数据库整体大小和磁盘空间占用明细，以定位空间增长源。

**观察到的现象**: OB-027, OB-053

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
du -sh /gaussdb/data/dn1/* | sort -rh | head -20
```

**关键发现**: 1. `/gaussdb/data` 分区使用率95%。2. `pg_database_size` 显示数据库总大小远大于预期。3. `du` 命令发现 `/gaussdb/data/dn1/pg_xlog/archive` 目录（归档目录）和 `/gaussdb/data/dn1/backups` 目录（自定义备份目录）占用空间巨大。其中 `backups` 目录下存在大量以时间戳命名的 `.tar.gz` 文件，部分文件体积很小（几KB）。

**考虑的假设**: C3-RC-03, C3-RC-01, C3-RC-04
**排除的假设**: C3-RC-03（表/索引膨胀）：检查 `pg_stat_user_tables` 和 `pg_stat_user_indexes`，未发现异常膨胀的表或索引。, C3-RC-01（归档阻塞）：检查 `pg_stat_archiver`，`last_archived_time` 正常，无连续失败记录，且归档目录大小在预期内。

### 根因确认 [T+25m]

深入检查备份目录和备份脚本配置，确认根因。

**确认根因**: C3-RC-04
**证据**: 1. 检查 `/gaussdb/data/dn1/backups` 目录，发现超过100个全量备份文件，最早的备份文件日期在6个月前。2. 查看定时任务（crontab）中的备份脚本，发现脚本逻辑为：`gs_basebackup -D /gaussdb/data/dn1/backups/backup_$(date +%Y%m%d_%H%M%S)`，每次备份都生成新目录，然后打包为 `backup_$(date +%Y%m%d_%H%M%S).tar.gz`。3. 脚本中没有任何删除旧备份文件的逻辑（如 `find ... -mtime +7 -delete`）。4. 部分小文件（几KB）是备份过程中因网络闪断或资源争抢导致 `gs_basebackup` 进程异常退出产生的残留文件。这些未清理的备份文件是磁盘空间耗尽的主要原因。

### 修复措施

清理历史备份文件，并修正备份策略。

**修复操作**:

- 1. 评估后，保留最近7天的备份文件，使用命令清理旧文件：`find /gaussdb/data/dn1/backups -name 'backup_*.tar.gz' -mtime +7 -delete`。
- 2. 修改备份脚本，在生成新备份前，先执行上述清理逻辑。
- 3. 考虑将备份目录迁移至独立的、容量更大的存储卷。
- 4. 清理后，磁盘使用率下降至65%，告警恢复。
