# 磁盘空间因临时文件堆积告急导致物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-BKP_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1`
  - `maintenance_work_mem` = `64MB`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: 并发执行的复杂查询（如多表JOIN、大结果集排序）所需内存超过 work_mem 配置，导致排序和哈希操作无法在内存中完成，必须将中间结果写入磁盘临时文件。
- **C3-RC-02** → **OB-026**: 数据库未配置自动清理临时文件（如未设置合适的 temp_file_limit 或清理机制失效），导致 /tmp 或 pg_tblspc 下的临时文件目录中累积了大量历史临时文件，占用大量磁盘空间。
- **OB-002** → **OB-026**: 持续生成的磁盘排序临时文件直接增加了 temp_files 目录的磁盘占用，加剧了空间消耗。
- **OB-026** → **OB-024**: temp_files 目录和数据库数据目录位于同一文件系统，临时文件的持续累积导致该文件系统的整体使用率超过告警阈值（如90%）。
- **OB-024** → **OB-051**: 备份工具 gs_basebackup 在执行物理全量备份时，需要在目标路径生成与源数据目录大小相近的备份文件。由于源数据所在磁盘空间已满，备份工具在检查目标路径时，发现即使目标路径有空间，但源端磁盘无足够空间生成必要的元数据或临时文件，导致备份进程判定为空间不足而失败。
- **OB-024** → **OB-004**: 磁盘空间不足导致数据库进程（包括后台进程和用户会话）在尝试写入数据文件、WAL日志或临时文件时，遇到 I/O 错误或长时间等待，使得查询响应时间显著增加。
- **OB-004** → **OB-005**: 部分需要大量磁盘空间的操作（如大事务、创建索引）因无法获得磁盘空间而长时间等待，表现为语句状态持续为 running 但无任何进展。
- **OB-005** → **OB-050**: 备份进程 gs_basebackup 在启动时需要获取数据库的一致性快照，可能被上述长时间 running 且持有锁的语句阻塞，最终因超时或无法获取快照而退出，返回非0错误码。
- **OB-051** → **OB-050**: 备份进程在初始化阶段检测到源端或目标端磁盘空间不足，直接报错并退出，返回非0错误码。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 通过 gsql 连接数据库，查询 `SELECT * FROM pg_stat_archiver;`，发现 `last_failed_time` 为NULL，`last_archived_wal` 和 `last_archived_time` 显示归档正常进行。检查 `pg_xlog` (或 `pg_wal`) 目录大小增长平稳，使用 `gs_ctl querybuild` 确认当前WAL LSN与归档LSN差距在正常范围内，未发现WAL积压。排除了归档阻塞导致WAL目录膨胀占满磁盘的可能性。

### 假设 2: C3-RC-03 — 表/索引膨胀致空间持续增长

- 支持该假设的 OB: OB-024, OB-027
- 排除证据: 使用 gsql 查询 `SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;` 并对比一周前的快照，发现主要业务表的大小增长与数据增量匹配，未出现异常翻倍。同时查询 `dbe_perf.stat_user_tables` 的 `n_dead_tup` 和 `last_vacuum`/`last_autovacuum`，确认autovacuum工作正常，死元组比例未超阈值。排除了表/索引膨胀作为主要空间消耗者的可能。

## 诊断过程

### 告警触发 [T+0m]

夜间定时物理备份任务失败告警。监控系统显示备份脚本返回码为 1，日志提示 'could not write to target directory' 或 'no space left on device' 相关错误。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

DBA 首先检查备份目标服务器磁盘空间，发现充足。于是登录主数据库节点进行检查。使用 `df -h` 发现数据库数据目录 `/gaussdb/data` 所在分区使用率达到 98%。初步怀疑是数据库文件增长导致。

**观察到的现象**: OB-024, OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -c "SELECT pg_size_pretty(pg_database_size(current_database()));"
```

**关键发现**: 数据库分区使用率98%，但查询数据库逻辑大小与昨日相比仅增长约5GB，与磁盘已满的近百GB缺口不符。

**考虑的假设**: C3-RC-03, C3-RC-01
**排除的假设**: C3-RC-03 (表膨胀证据不足), C3-RC-01 (归档正常)

### 排查过程 [T+25m]

排除常见原因后，开始定位具体占用空间的文件。使用 `du -sh /gaussdb/data/*` 和 `find /gaussdb/data -type f -size +100M -exec ls -lh {} \; | head -20` 进行大文件查找。发现 `/gaussdb/data/base/pgsql_tmp` 目录异常巨大，占用超过 70GB 空间。同时，业务监控显示部分复杂报表查询响应时间从几分钟延长到超时。

**观察到的现象**: OB-026, OB-004, OB-005

**执行的命令**:

```sql
du -sh /gaussdb/data/*
```

```sql
find /gaussdb/data -name "pgsql_tmp" -type d | xargs du -sh
```

```sql
gsql -c "SELECT datname, pid, query_start, query, state FROM pg_stat_activity WHERE state='active' AND query LIKE '%ORDER BY%' OR query LIKE '%JOIN%';"
```

```sql
gsql -c "SELECT * FROM dbe_perf.statement WHERE query LIKE '%ORDER BY%' ORDER BY start_time DESC LIMIT 5;"
```

**关键发现**: 临时文件目录 `/gaussdb/data/base/pgsql_tmp` 占用70GB+。活动会话中有多个长时间运行的复杂查询，涉及多表关联和排序。

**考虑的假设**: C3-RC-02, B1-RC-04

### 根因确认 [T+40m]

深入分析临时文件生成原因。检查数据库参数并分析慢查询。

**确认根因**: C3-RC-02, B1-RC-04
**证据**: 1. 执行 `gsql -c "SHOW work_mem;"` 确认 work_mem 设置为 4MB，对于当前的复杂查询负载明显偏小。2. 查询 `SELECT * FROM dbe_perf.statement_complex_runtime` 历史记录，发现大量查询的 `sort_spill_count` 和 `hash_spill_count` 大于0。3. 检查 `temp_file_limit` 设置为 -1（无限制）。4. 观察到 `/gaussdb/data/base/pgsql_tmp` 目录下文件时间戳跨度达数周，且文件数量极多，表明临时文件从未被自动清理。结论：work_mem 配置过低导致大量查询溢出到磁盘生成临时文件，而数据库未有效清理这些临时文件，两者共同导致磁盘被占满，进而使得备份进程因空间不足而失败。

### 修复措施

采取紧急措施释放空间并调整配置防止复发。

**修复操作**:

- 1. 在业务低峰期，手动停止部分非关键长时间查询。
- 2. 安全地清理历史临时文件：`find /gaussdb/data/base/pgsql_tmp -type f -mtime +1 -delete`。
- 3. 调整数据库参数：通过 gsql 执行 `ALTER SYSTEM SET work_mem TO '32MB';` 并重启生效（或reload）。
- 4. 评估并设置合理的 `temp_file_limit`，例如 `ALTER SYSTEM SET temp_file_limit TO '10GB';`。
- 5. 增加磁盘空间使用率监控，并设置针对 `pgsql_tmp` 目录大小的专项监控。
- 6. 清理空间后，重新执行备份任务成功。
