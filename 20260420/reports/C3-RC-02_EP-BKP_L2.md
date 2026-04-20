# 磁盘临时文件堆积导致gs_basebackup物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `temp_file_limit` = `-1`
  - `work_mem` = `4MB`
  - `data_directory` = `/gaussdb/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 数据库服务器上未清理的临时文件（如排序、hash溢出产生的temp files）持续占用磁盘空间，导致数据盘整体使用率超过告警阈值。
- **OB-024** → **OB-051**: 由于整个数据盘空间已接近耗尽，备份工具（如gs_basebackup）在尝试创建备份文件时，其指定的目标路径（位于同一数据盘）剩余空间不足，无法写入完整的备份数据。
- **OB-051** → **OB-050**: 备份进程（如gs_basebackup）在写入备份文件时因磁盘空间不足而遭遇I/O错误，进程异常终止，并返回非0的退出码，导致备份任务失败。

## 诊断过程

### 告警触发 [T+0m]

DBA收到备份系统告警，显示凌晨的例行物理备份任务失败。告警信息显示备份进程（gs_basebackup）以非0退出码（错误码28）退出，备份日志中提示“No space left on device”。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

DBA首先登录主数据库节点，检查备份目标路径的磁盘空间。发现备份目录所在的`/gaussdb`分区使用率已达99%。初步怀疑是备份文件本身过大或WAL日志堆积。

**观察到的现象**: OB-024, OB-051

**执行的命令**:

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/backup/*
```

```sql
ls -lh /gaussdb/data/pg_wal/ | tail -5
```

**关键发现**: `/gaussdb`分区使用率99%，但备份目录为空（上次备份失败未生成文件），WAL目录大小正常。这表明是其他文件占用了空间。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-06
**排除的假设**: C3-RC-03（表膨胀）：使用`SELECT pg_size_pretty(pg_database_size('postgres'));`查询数据库大小，与历史基线相比无明显增长。, C3-RC-05（日志无限增长）：检查`/gaussdb/data/pg_log`目录，日志文件大小和轮转策略正常。, C3-RC-06（WAL无法回收）：查询`SELECT * FROM pg_stat_replication;`和`SELECT pg_walfile_name(pg_current_wal_lsn());`，主备复制状态正常，无延迟，WAL可正常回收。

### 根因确认 [T+25m]

排除了常见原因后，DBA将排查重点转向数据库临时文件。通过查询系统视图和检查临时文件目录，发现了大量未清理的临时文件。

**确认根因**: C3-RC-02
**证据**: 1. 执行SQL `SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='postgres';` 发现`temp_files`计数和`temp_bytes`总量异常高，远超日常水平。
2. 在操作系统层面检查数据库临时文件目录：`ls -lh /gaussdb/data/base/pgsql_tmp/`，发现存在大量以`pgsql_tmp`开头的文件，总大小超过200GB，且文件创建时间分散在过去一周，表明它们未被自动清理。
3. 结合`work_mem`配置较小（4MB）和近期存在大量复杂报表查询（涉及大表排序和Hash连接）的运维记录，判断这些临时文件是查询溢出到磁盘时产生，且由于未知原因（可能是进程异常退出或清理机制故障）未被及时删除。

### 修复措施

清理临时文件并优化配置，恢复备份。

**修复操作**:

- 1. 在确认无活跃查询使用这些临时文件后，手动清理：`rm -f /gaussdb/data/base/pgsql_tmp/pgsql_tmp*`。
- 2. 清理后，`/gaussdb`分区使用率降至70%。
- 3. 立即手动执行备份命令 `gs_basebackup -D /gaussdb/backup/full_$(date +%Y%m%d) -h 127.0.0.1 -p 5432`，备份成功完成。
- 4. 长期措施：a) 审查并优化引发大量临时文件的SQL语句，考虑增加索引或调整`work_mem`。b) 设置crontab任务定期检查并清理残留的临时文件。c) 考虑将备份目录挂载到独立的、空间充足的存储卷。
