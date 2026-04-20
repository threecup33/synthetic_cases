# 因日志轮转配置错误导致数据库磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `log_directory` = `pg_log`
  - `log_rotation_age` = `0`
  - `log_rotation_size` = `0`
  - `data_directory` = `/gaussdb/data/db1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-05** → **OB-025**: 由于日志轮转配置（log_rotation_age, log_rotation_size）被错误设置为0或极大值，且日志清理脚本失效，导致pg_log目录下的数据库运行日志文件（如postgresql-2024-*.log）持续累积，无法被自动清理或归档，目录大小随时间线性增长。
- **OB-025** → **OB-024**: pg_log目录位于数据库数据盘上，其无限增长的文件占用了大量磁盘空间，最终导致数据盘使用率超过告警阈值（如90%），触发磁盘空间告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（IP: 192.168.1.10）的数据盘使用率达到95%，超过90%的告警阈值。告警信息显示磁盘剩余空间不足10GB。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库整体大小和表空间使用情况，未发现异常增长。随后检查数据目录下各子目录大小，发现pg_log目录占用空间异常巨大。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('postgres');"
```

```sql
gsql -d postgres -c "SELECT spcname, pg_tablespace_size(oid) FROM pg_tablespace;"
```

```sql
du -sh /gaussdb/data/db1/* | sort -rh
```

```sql
ls -lh /gaussdb/data/db1/pg_log/ | head -20
```

**关键发现**: 1. 数据库总大小和表空间大小正常，无突增。2. `du`命令显示`/gaussdb/data/db1/pg_log`目录占用超过200GB，远超正常水平（通常为几GB）。3. `ls`命令显示pg_log目录下存在大量历史日志文件，文件名如`postgresql-2024-01-*.log`，最早的日志文件可追溯到数月前，且文件数量极多。

**考虑的假设**: C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-03: 表/索引膨胀致空间持续增长。排除证据：查询`pg_database_size`和表空间大小未发现异常增长。, C3-RC-06: 主备复制延迟致主库保留WAL无法回收。排除证据：检查`pg_xlog`（或`pg_wal`）目录大小正常，且`gsql -c 'SELECT * FROM pg_stat_replication;'`显示备库复制状态正常，无延迟。

### 根因确认 [T+25m]

DBA检查数据库日志相关配置，并查看是否存在日志清理任务。

**确认根因**: C3-RC-05
**证据**: 1. 执行`gsql -c 'SHOW log_rotation_age; SHOW log_rotation_size;'`，结果显示两个参数均为`0`。这意味着日志文件永远不会基于时间或大小进行自动轮转和清理。2. 检查crontab (`crontab -l`) 和系统日志清理配置（如logrotate），未发现针对`/gaussdb/data/db1/pg_log`目录的定期清理任务。3. 结合`pg_log`目录下存在大量陈旧日志文件的现象，确认根因为日志轮转配置错误（禁用）且缺乏外部清理机制，导致日志文件无限累积。

### 修复措施

临时清理历史日志并修正日志配置，建立长期维护机制。

**修复操作**:

- 1. 临时措施：备份并删除部分陈旧的历史日志文件以释放空间：`find /gaussdb/data/db1/pg_log -name "postgresql-2024-0[1-9]-*.log" -mtime +30 -exec rm {} \;`
- 2. 配置修正：通过`gs_guc reload`命令修改`postgresql.conf`中的日志轮转参数：`gs_guc reload -D /gaussdb/data/db1 -c "log_rotation_age=1d" -c "log_rotation_size=100MB"`。
- 3. 长期维护：在操作系统的logrotate配置中增加对`/gaussdb/data/db1/pg_log`目录的轮转和压缩策略，并设置保留期限（如保留30天）。
