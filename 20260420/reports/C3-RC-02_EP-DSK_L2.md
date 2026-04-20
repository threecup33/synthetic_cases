# 临时文件目录占满导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1 (unlimited)`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-02** → **OB-026**: 数据库服务器上存在大量由历史查询生成的临时文件（位于 pg_tblspc 或 base/pgsql_tmp），这些文件未被操作系统或数据库进程（如 autovacuum）自动清理，导致临时文件目录占用空间持续累积。
- **OB-026** → **OB-002**: 临时文件目录空间被历史文件占满，当新的查询需要执行磁盘排序或 Hash 溢出操作并生成新的临时文件时，由于目录剩余空间不足，导致文件创建和写入速度极慢，表现为查询执行过程中 temp files 生成异常缓慢。
- **OB-002** → **OB-024**: 临时文件目录（通常是数据盘的一部分）的占用空间持续处于高位，直接导致该磁盘分区的整体使用率超过告警阈值（例如 90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的数据盘使用率达到 92%，超过 90% 的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA 登录主节点，首先检查数据库总大小和表空间使用情况，未发现异常增长。接着检查 WAL 日志和归档状态。

**观察到的现象**: OB-026

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('my_db');"
```

```sql
gsql -d postgres -c "SELECT spcname, pg_tablespace_size(oid) FROM pg_tablespace;"
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 数据库总大小稳定，表空间无异常，WAL 目录大小正常，归档状态正常。但发现 `/gaussdb/data/dn1/base/pgsql_tmp` 目录占用空间异常巨大，达到 150GB。

**考虑的假设**: C3-RC-03, C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-03：表/索引膨胀。通过检查表大小和膨胀率（`pg_relation_size`, `pgstattuple`），未发现近期有表或索引异常膨胀。, C3-RC-01：归档失败致WAL堆积。`pg_stat_archiver` 显示 last_archived_time 正常，WAL 目录大小正常。, C3-RC-06：主备延迟致WAL无法回收。通过 `gsql -c 'SELECT * FROM pg_stat_get_wal_senders();'` 检查，备库 replay_lsn 与主库 flush_lsn 差距很小，复制延迟正常。

### 根因确认 [T+25m]

深入分析临时文件目录，发现大量以 `pgsql_tmp` 开头的文件，创建时间分散在过去几周。同时观察到当前有查询因磁盘排序正在生成新的临时文件，但速度极慢。检查数据库参数，确认 `work_mem` 设置较低（4MB），且 `temp_file_limit` 为 -1（无限制）。

**执行的命令**:

```sql
ls -laht /gaussdb/data/dn1/base/pgsql_tmp | head -20
```

```sql
find /gaussdb/data/dn1/base/pgsql_tmp -type f -name 'pgsql_tmp*' -mtime +1 | wc -l
```

```sql
gsql -d postgres -c "SELECT pid, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE pid <> pg_backend_pid() AND temp_files > 0;"
```

```sql
gsql -d postgres -c "SHOW work_mem; SHOW temp_file_limit;"
```

**确认根因**: C3-RC-02
**证据**: 1. `/gaussdb/data/dn1/base/pgsql_tmp` 目录下存在超过 10 万个历史临时文件，总大小 150GB，最早的文件创建于一个月前。2. 数据库参数 `temp_file_limit` 为 -1，未限制临时文件总大小。3. 操作系统或数据库的临时文件清理机制（如定时任务或进程退出清理）未生效，导致文件长期堆积。4. 当前活跃查询因目录空间不足，生成临时文件（OB-002）受阻，但根本原因是历史文件未清理（C3-RC-02）占满了空间。

### 修复措施

清理历史临时文件，并优化配置防止问题复发。

**修复操作**:

- 在业务低峰期，停止数据库实例：`gs_ctl stop -D /gaussdb/data/dn1`。
- 备份后，安全删除历史临时文件：`find /gaussdb/data/dn1/base/pgsql_tmp -type f -name 'pgsql_tmp*' -mtime +0 -delete`。
- 启动数据库实例：`gs_ctl start -D /gaussdb/data/dn1`。
- 调整数据库参数：`gs_guc reload -D /gaussdb/data/dn1 -c 'temp_file_limit=10GB'`，限制单个会话临时文件总大小。
- 设置操作系统定时任务，定期清理超过1天的临时文件（需确保无活跃查询正在使用）。
- 评估并适当调大 `work_mem` 参数，减少磁盘排序的发生。
