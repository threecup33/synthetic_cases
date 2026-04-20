# 版本升级后优化器行为变更引发全表扫描与磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `4MB`
  - `shared_buffers` = `8GB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-14** → **OB-003**: 数据库从5.x版本升级到6.x后，优化器对包含多个OR条件的复杂查询的成本估算模型发生变更，导致对特定数据分布的查询错误地选择了全表扫描而非索引扫描。
- **OB-003** → **OB-001**: 执行计划突变后，原本使用索引的查询改为对核心业务表进行全表扫描，需要从磁盘读取大量数据页。
- **OB-001** → **OB-002**: 全表扫描产生的大量中间结果，在并发执行时，由于work_mem配置有限，导致大量排序和Hash操作无法在内存中完成，必须溢出到磁盘的临时文件中。
- **OB-002** → **OB-004**: 磁盘排序和Hash溢出产生了大量的临时文件I/O，严重拖慢了查询的执行速度，导致业务端感知的查询响应时间显著升高。
- **OB-004** → **OB-028**: 大量并发查询因响应时间变慢而长时间运行，持续产生全表扫描和临时文件读写，导致磁盘I/O队列饱和，系统监控显示磁盘await指标持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了相关业务表，确认表上存在与查询条件匹配的复合索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询，发现执行计划中明确显示了索引的存在，但优化器估算使用索引的成本高于全表扫描，因此主动选择了全表扫描，排除了索引缺失的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，使用`iostat -x 1`命令观察，发现数据盘（`/dev/sdb`）的`await`指标持续在150ms以上，`%util`接近100%，表明磁盘I/O已饱和。同时，业务侧反馈多个关键查询响应缓慢，部分页面超时。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+15m]

DBA首先怀疑是缺少索引导致的全表扫描。登录主库，使用gsql检查慢查询和活跃会话。

**观察到的现象**: OB-018, OB-005, OB-001, OB-002

**执行的命令**:

```sql
gsql -d mydb -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d mydb -c "\d+ core_order_table"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM core_order_table WHERE region_id=5 AND (status='PENDING' OR status='PROCESSING' OR last_update_time > now() - interval '1 day');"
```

**关键发现**: 1. 活跃会话中有大量相同的查询，状态为‘active’，执行时间超过5分钟。2. 目标表`core_order_table`上存在索引`idx_region_status`(region_id, status)和`idx_last_update`(last_update_time)。3. 对其中一个慢查询进行执行计划分析，发现优化器选择了对`core_order_table`进行全表扫描（Seq Scan），并在内存不足时进行了磁盘排序（Sort Method: external merge Disk: 10240kB）。这与索引存在的现象矛盾。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (通过检查表结构和执行计划，确认索引存在但未被使用)

### 根因确认 [T+45m]

排除索引缺失后，DBA将注意力转向优化器本身。回忆起一周前数据库从5.0版本升级到了6.0版本。怀疑是版本升级带来的优化器行为变化。通过对比历史执行计划（如有慢查询日志）和当前执行计划，并查阅6.0版本的Release Notes进行验证。

**执行的命令**:

```sql
gsql -d mydb -c "SET enable_seqscan=off; EXPLAIN SELECT * FROM core_order_table WHERE region_id=5 AND (status='PENDING' OR status='PROCESSING' OR last_update_time > now() - interval '1 day');"
```

```sql
gsql -d mydb -c "SELECT current_setting('server_version_num');"
```

**确认根因**: B1-RC-14
**证据**: 1. 强制禁用全表扫描（`enable_seqscan=off`）后，相同的查询生成了使用索引`idx_region_status`和`idx_last_update`的Bitmap Index Scan计划，且估算行数大幅减少。这证明索引是有效的。2. 对比升级前的慢查询日志存档，相同的SQL在5.0版本中一直使用索引扫描。3. GaussDB 6.0的Release Notes中提到‘优化器改进了对包含多个OR条件的查询的成本估算’。结合当前现象，确认为版本升级后，优化器对特定复杂OR条件查询的成本计算模型变更，错误地高估了索引扫描成本，导致执行计划突变，选择了灾难性的全表扫描。

### 修复措施

为快速恢复业务，采取临时规避措施，并规划长期解决方案。

**修复操作**:

- 【临时措施】在业务应用层，对受影响的SQL语句添加优化器提示（Hint），强制其使用索引，例如：`SELECT /*+ indexscan(core_order_table idx_region_status) */ ...`。
- 【临时措施】在数据库会话级为特定查询设置`enable_seqscan=off`。
- 【长期措施】收集更详细的表统计信息：`ANALYZE VERBOSE core_order_table;`。
- 【长期措施】考虑使用Plan Guide（如果版本支持）或SQL Patch来固定该查询的执行计划。
- 【复盘】将此次案例纳入版本升级检查清单，强调升级后需对核心业务SQL进行执行计划复审。
