# 临时文件堆积致磁盘满，归档失败引发主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 大量未清理的临时文件（如排序、Hash溢出产生的temp files）持续占用磁盘空间，导致数据库所在分区的磁盘使用率快速上升并超过告警阈值（如90%）。
- **OB-024** → **OB-037**: 磁盘使用率超过阈值后，归档命令（archive_command）尝试将WAL日志移动到归档目录时，由于目标磁盘空间不足或数据库所在文件系统已满，导致归档命令执行失败，返回非零退出码。
- **OB-037** → **OB-034**: 归档命令持续失败，导致主库无法及时清理已传输给备库的旧WAL日志。主库必须保留这些WAL日志以备未来可能的归档或复制需求，因此WAL目录持续增长。当WAL目录占满磁盘空间后，主库的WAL发送进程（WAL sender）因无法写入新的WAL而阻塞，进而导致备库接收和回放WAL的进度停滞，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过30分钟。同时收到磁盘空间使用率超过90%的告警。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录备库，使用gsql检查复制状态。发现sent_lsn与replay_lsn差距持续扩大。登录主库，检查WAL发送进程状态和归档状态。

**观察到的现象**: OB-034, OB-037, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time IS NOT NULL ORDER BY last_failed_time DESC LIMIT 5;"
```

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/pg_xlog/* 2>/dev/null | sort -rh | head -10
```

**关键发现**: 1. 备库replay_lsn远落后于主库sent_lsn。2. pg_stat_archiver显示last_failed_count持续增加，last_failed_wal文件堆积。3. 数据库数据目录（/data/gaussdb）所在分区使用率达99%。4. WAL目录（pg_xlog）大小正常，但发现/data/gaussdb/base/pgsql_tmp目录异常巨大。

**考虑的假设**: C3-RC-06, C3-RC-01
**排除的假设**: C3-RC-06（主备复制延迟致主库保留WAL无法回收）：检查发现主库pg_xlog目录大小并未异常膨胀，且pg_stat_archiver显示是归档命令执行失败，而非备库延迟导致WAL保留。, C3-RC-01（归档进程长期阻塞致WAL无法释放）：归档进程（archiver）本身并未Hang，日志显示是命令执行失败（exit code 1），且失败原因是目标路径空间问题，但根本原因是源端磁盘已满。

### 根因确认 [T+25m]

深入调查占用磁盘空间的文件。发现大量临时文件堆积在pgsql_tmp目录下，且文件创建时间跨度达数周。检查数据库参数和近期慢SQL。

**执行的命令**:

```sql
find /data/gaussdb/base/pgsql_tmp -name "pgsql_tmp*" -type f -exec ls -lh {} \; | head -20
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SHOW work_mem; SHOW temp_file_limit;"
```

```sql
gsql -d postgres -c "SELECT query, temp_blks_written FROM dbe_perf.statement_history WHERE temp_blks_written > 10000 ORDER BY temp_blks_written DESC LIMIT 5;"
```

**确认根因**: C3-RC-02
**证据**: 1. pg_stat_database显示temp_files和temp_bytes指标在近期业务高峰后异常高，且未回落。2. 文件系统上存在数十GB的以`pgsql_tmp`开头的未清理临时文件。3. 参数`temp_file_limit`设置为-1（无限制）。4. statement_history中定位到数条产生大量临时文件（temp_blks_written）的复杂排序/聚合查询，这些查询在work_mem（64MB）不足时溢出了磁盘。综合判断，根本原因是大量临时文件未自动清理，占满磁盘，导致归档失败，进而阻塞WAL发送，引发复制延迟。

### 修复措施

清理临时文件释放空间，恢复归档和复制，并调整参数防止复发。

**修复操作**:

- 在业务低峰期，手动清理部分历史临时文件：`find /data/gaussdb/base/pgsql_tmp -name "pgsql_tmp*" -mtime +7 -type f -delete`（谨慎操作，确认文件可删）。
- 磁盘空间释放后，归档命令自动恢复执行，观察pg_stat_archiver的last_archived_wal开始前进。
- 主库WAL发送进程恢复，备库复制延迟逐渐下降至0。
- 调整数据库参数：`gs_guc reload -D /data/gaussdb -c "temp_file_limit=10GB"`，限制单个会话可使用的临时文件总大小。
- 优化相关高消耗临时文件的SQL语句，考虑增加索引或调整work_mem。
