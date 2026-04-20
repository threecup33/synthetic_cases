# work_mem配置过低导致批量报表查询性能严重退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `work_mem` = `4MB`
  - `shared_buffers` = `8GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如4MB），当并发执行包含排序（ORDER BY）或哈希聚合（GROUP BY）的查询时，每个会话可用的内存不足以在内存中完成排序操作，导致数据库必须将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-004**: 磁盘I/O速度远慢于内存访问，大量临时文件的读写操作导致查询执行时间从毫秒级激增至数秒甚至数十秒，表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

上午10点业务高峰时段，DBA收到应用团队告警，称批量报表生成模块的多个关键查询响应时间从平时的2-3秒骤增至30秒以上，部分查询超时，导致报表任务积压。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先检查当前活跃会话和慢查询。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' AND now() - query_start > interval '10s' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, backend_start, xact_start, query_start, state_change, waiting, state, query FROM pg_stat_activity WHERE state='active' AND now() - query_start > interval '10s';"
```

**关键发现**: 发现多个会话长时间处于‘active’状态，执行的SQL均为涉及大表（千万级）的复杂报表查询，包含多个ORDER BY和GROUP BY子句。系统负载（load average）和CPU使用率并未达到瓶颈。

**考虑的假设**: B1-RC-01, B1-RC-04, C4-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：通过EXPLAIN分析慢查询计划，发现优化器已正确使用了相关索引进行数据过滤，但执行计划中出现了‘Sort Method: external merge Disk’的提示，表明问题可能不在索引缺失。, C4-RC-01（随机读负载突增）：检查操作系统iostat和数据库的pg_stat_statements，未发现异常的随机读I/O模式，磁盘await指标在正常范围内。

### 根因确认 [T+20m]

进一步分析执行计划和数据库临时文件使用情况，确认根因。

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) <其中一个慢查询SQL>;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='<业务库名>';"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

```sql
gsql -d postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name IN ('work_mem', 'maintenance_work_mem');"
```

**确认根因**: B1-RC-04
**证据**: 1. EXPLAIN ANALYZE输出明确显示多个排序节点（Sort Node）的‘Sort Method’为‘external merge Disk’，且‘Temp Written’字节数巨大（GB级别）。2. 查询pg_stat_database发现业务库的temp_files计数和temp_bytes在告警时段内急剧增长。3. 检查参数确认work_mem全局设置为4MB，对于当前并发下处理大量数据的排序操作严重不足。综合判断，根因为work_mem配置过低，导致大量排序操作溢出到磁盘，引发性能严重退化。

### 修复措施

根据业务查询特征和系统资源情况，动态调整work_mem参数，并优化查询。

**修复操作**:

- 在业务低峰期，通过gsql执行：`ALTER SYSTEM SET work_mem TO '64MB';` 并执行`SELECT pg_reload_conf();`使参数生效。调整值基于对典型查询内存需求的评估和系统可用内存。
- 建议应用团队对部分超大规模报表查询进行业务拆分，减少单次查询的数据处理量。
- 将work_mem参数优化纳入数据库配置基线，并建立定期评审机制。
