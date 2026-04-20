# work_mem配置不足导致报表查询性能严重退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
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
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: 当并发执行的查询需要进行排序或哈希操作时，由于每个会话分配的work_mem（默认4MB）不足以在内存中完成操作，数据库被迫将中间结果写入磁盘临时文件，导致大量temp files生成。
- **OB-002** → **OB-028**: 大量并发查询同时向磁盘写入和读取临时文件，导致磁盘I/O队列深度增加，I/O等待时间（await）显著升高，磁盘成为性能瓶颈。
- **OB-028** → **OB-004**: 高磁盘I/O等待时间直接导致依赖这些临时文件的查询执行时间大幅增加，表现为查询响应时间异常升高，部分复杂报表查询从秒级变为分钟级。

## 诊断过程

### 告警触发 [T+0m]

业务部门报告，每日上午10点定时运行的批量报表查询响应时间从平时的平均5秒激增至3分钟以上，部分查询超时，导致下游数据应用无法按时更新。监控系统显示数据库主节点查询平均响应时间曲线出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和资源使用情况。使用gsql连接数据库，查询dbe_perf.session_stat视图和操作系统iostat工具。

**观察到的现象**: OB-018, OB-002, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state='active' AND query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%' LIMIT 10;"
```

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='report_db';"
```

**关键发现**: 1. 发现大量活跃会话正在执行包含ORDER BY和GROUP BY的复杂报表查询。2. iostat显示数据库数据盘（/gaussdb/data）的await指标持续在100ms以上，util接近100%，I/O压力极大。3. 目标数据库的temp_files和temp_bytes在短时间内急剧增长。

**考虑的假设**: B1-RC-01, B1-RC-10, B1-RC-04
**排除的假设**: B1-RC-01 (缺少必要索引)：通过EXPLAIN分析几个慢查询，发现执行计划中排序步骤的代价估算很高，但相关字段上已存在索引，且计划显示使用了这些索引进行数据过滤，问题出在排序阶段本身。, B1-RC-10 (连接数过高致资源争抢)：当前活跃连接数约为150，远未达到max_connections上限，且CPU使用率（约60%）和load average（约为CPU核数）未达到极端争抢程度，主要瓶颈在I/O。

### 根因确认 [T+20m]

聚焦于排序操作和临时文件生成。进一步分析单个慢查询的详细执行计划，并检查数据库内存相关参数配置。

**确认根因**: B1-RC-04
**证据**: 1. 对典型慢查询执行 `EXPLAIN (ANALYZE, BUFFERS) ...`，在输出中明确观察到 `Sort Method: external merge Disk: 123456kB`，表明排序因内存不足使用了磁盘。2. 检查数据库参数 `SHOW work_mem;`，结果为4MB。3. 估算该查询排序数据集大小约为50MB，远大于单个会话可用的work_mem。4. 结合之前观察到的temp_files激增和高磁盘I/O等待，确认根因为work_mem配置过低，无法容纳并发报表查询产生的排序中间结果，导致大量磁盘I/O，进而引发查询性能严重退化。

### 修复措施

根据业务优先级和系统资源情况，采取分级调整策略。

**修复操作**:

- 1. 在业务低峰期，通过gsql动态调整work_mem参数：`ALTER SYSTEM SET work_mem TO '32MB';` 并执行 `SELECT pg_reload_conf();` 使配置生效。此值为初步调整，旨在缓解当前紧急问题。
- 2. 为特定的报表用户会话在连接时设置更高的work_mem：`SET work_mem = '64MB';`，确保关键任务优先获得资源。
- 3. 优化报表查询SQL，对于可分区的大表，建议业务方增加时间过滤条件，减少单次排序的数据量。
- 4. 制定长期优化方案：评估服务器总内存，结合max_connections和典型工作负载，重新计算合理的work_mem、maintenance_work_mem等内存参数，并在后续变更窗口更新postgresql.conf文件。
