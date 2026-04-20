# work_mem配置过低引发磁盘排序风暴，导致磁盘空间告警与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `1MB`
  - `temp_file_limit` = `-1`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem配置过低（如1MB），当复杂查询（如多表JOIN、大结果集排序）需要的内存超过此限制时，优化器无法在内存中完成排序或Hash操作，被迫将中间结果写入磁盘临时文件。
- **OB-002** → **OB-026**: 大量并发查询同时触发磁盘排序，在数据库的临时文件目录（如`$GAUSSLOG/pg_tmp`）下生成大量临时文件，导致该目录占用空间急剧增长。
- **OB-026** → **OB-028**: 临时文件目录所在磁盘分区空间被大量临时文件快速消耗，同时这些查询频繁读写临时文件，导致磁盘I/O队列深度增加，平均等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O成为瓶颈，所有依赖磁盘I/O的查询（包括那些需要读写临时文件的查询）响应时间显著变慢，整体查询延迟异常升高。
- **OB-026** → **OB-024**: 临时文件目录占用空间持续增长，最终导致该磁盘分区的整体使用率超过告警阈值（如90%），触发磁盘空间告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004
- 排除证据: 通过`gsql`连接数据库，使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询语句，发现执行计划中确实使用了索引扫描（Index Scan），且`Index Cond`条件合理。同时查询`dbe_perf.statement`视图，确认慢查询的`planid`未发生突变，排除了因缺少索引导致全表扫描进而引发性能问题的可能。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点`/data`分区磁盘使用率达到92%，超过90%的告警阈值。同时，应用侧反馈多个报表查询响应时间从平时的秒级变为分钟级。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+10m]

DBA首先登录主节点，检查磁盘空间占用详情。发现`/data/gaussdb/data/base/pg_tmp`目录大小异常，占用了近30GB空间。同时，使用`iostat -x 1`观察磁盘I/O，发现`await`指标持续在100ms以上。通过`gsql`连接数据库，检查当前活跃会话。

**观察到的现象**: OB-026, OB-028, OB-002

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/pg_tmp
```

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SELECT query, planid, total_time, rows FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: 1. `/data/gaussdb/data/base/pg_tmp`目录异常巨大。2. 磁盘`await`持续高位。3. `dbe_perf.stat_database`显示`temp_files`和`temp_bytes`在过去一小时内激增。4. 多个活跃会话正在执行包含`ORDER BY`和`GROUP BY`的复杂报表查询。

**考虑的假设**: B1-RC-01, B1-RC-04
**排除的假设**: B1-RC-01：通过分析慢查询执行计划，确认相关查询已使用索引，并非全表扫描。

### 根因确认 [T+25m]

DBA深入分析具体查询的执行计划细节，并检查数据库内存相关配置。

**确认根因**: B1-RC-04
**证据**: 对其中一个典型慢查询执行`EXPLAIN (ANALYZE, BUFFERS, VERBOSE)`，在计划输出中明确看到`Sort Method: external merge Disk: 10240kB`，表明排序操作因内存不足而使用了磁盘。随后检查数据库参数`show work_mem;`，发现其值仅为`1MB`。该值远低于处理当前业务查询（涉及百万级结果集排序和Hash聚合）所需的内存，导致大量并发查询同时触发磁盘排序，生成海量临时文件，占满磁盘空间并引发I/O瓶颈。

### 修复措施

临时清理磁盘空间并动态调整work_mem参数，长期优化需结合业务负载评估。

**修复操作**:

- 1. 使用`gsql`终止部分非关键的长查询会话以释放临时文件锁：`SELECT pg_terminate_backend(pid);`。
- 2. 在业务低峰期，动态调整`work_mem`参数至一个更合理的值（如16MB）：`gs_guc reload -D /data/gaussdb/data -c "work_mem=16MB";`。
- 3. 观察临时文件目录大小逐渐回落，磁盘I/O等待恢复正常。
- 4. 建议后续根据业务查询的典型内存需求，在`postgresql.conf`中设置更合理的`work_mem`值，并考虑对特定会话或用户通过`SET`命令进行单独调整。
