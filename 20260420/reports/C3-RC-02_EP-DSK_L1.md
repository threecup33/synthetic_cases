# 主库数据盘空间告警，根因为临时文件目录积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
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
  - `temp_file_limit` = `-1`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-02** → **OB-026**: 由于数据库参数 `temp_file_limit` 设置过大或未生效，且未配置定期清理任务，导致大量查询产生的临时文件（如排序、Hash溢出）在 `pg_tblspc` 或默认表空间下的临时文件目录中持续累积，占用大量磁盘空间。
- **OB-026** → **OB-024**: 临时文件目录（通常位于 `$GAUSSHOME/pg_tblspc/` 下的子目录或数据目录的 `base/pgsql_tmp`）占用了数据库主数据盘的大量空间，直接导致该磁盘分区的使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库（Primary）所在服务器的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。告警信息提示数据库可能无法写入新数据或WAL日志。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库服务器，首先检查数据库数据目录和WAL目录的大小，发现WAL目录大小正常。接着使用 `gsql` 连接到数据库，检查数据库总大小和表空间使用情况。

**观察到的现象**: OB-026

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_database_size('postgres');"
```

```sql
gsql -d postgres -p 26000 -c "SELECT spcname, pg_tablespace_size(oid) FROM pg_tablespace;"
```

```sql
find /data/gaussdb/data -name "pgsql_tmp" -type d | xargs du -sh
```

```sql
ls -lh /data/gaussdb/data/base/pgsql_tmp/ | head -20
```

**关键发现**: 1. `/data` 分区使用率95%。2. WAL目录 (`pg_xlog`) 大小仅占5GB，正常。3. 数据库总大小约200GB，与预期相符。4. 发现 `/data/gaussdb/data/base/pgsql_tmp` 目录异常巨大，占用超过300GB空间，内部有大量以 `pgsql_tmp` 开头的文件，部分文件创建时间为数天前。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-01
**排除的假设**: C3-RC-03（表/索引膨胀）：检查 `pg_stat_user_tables` 的 `n_dead_tup` 和 `pg_relation_size`，未发现异常膨胀的表。, C3-RC-05（日志文件无限增长）：检查 `pg_log` 目录，大小正常，且日志已配置轮转。, C3-RC-01（归档阻塞致WAL无法释放）：检查 `pg_stat_archiver`，`last_failed_time` 为NULL，且 `archived_count` 持续增长，归档正常。

### 根因确认 [T+30m]

确认临时文件目录是空间占用的主要来源。进一步检查数据库参数和近期运行的大查询。

**确认根因**: C3-RC-02
**证据**: 1. 执行 `gsql -c 'SHOW temp_file_limit;'` 显示为 `-1`（无限制）。2. 查询 `dbe_perf.session_stat_activity` 历史记录（结合日志）发现，过去一周有多个复杂报表查询因 `work_mem` 不足触发了磁盘排序和Hash，生成了大量临时文件。3. 操作系统层面确认无定时任务清理 `pgsql_tmp` 目录。4. 临时文件未被数据库会话自动清理，因为部分会话异常终止或 `temp_file_limit` 未限制，导致文件残留。

### 修复措施

清理临时文件并调整配置防止复发。

**修复操作**:

- 在业务低峰期，停止数据库服务：`gs_ctl stop -D /data/gaussdb/data -m fast`。
- 安全删除临时文件：`rm -rf /data/gaussdb/data/base/pgsql_tmp/*`。
- 重启数据库服务：`gs_ctl start -D /data/gaussdb/data`。
- 修改数据库参数，设置合理的 `temp_file_limit`（例如100GB）：`gs_guc reload -D /data/gaussdb/data -c "temp_file_limit=102400"`。
- 优化相关查询，增加 `work_mem` 或改进SQL，减少磁盘临时文件产生。
- 建立运维规范，定期检查并清理残留的临时文件。
