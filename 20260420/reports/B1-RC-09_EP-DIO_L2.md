# 并行查询配置过高引发磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-09_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-09 — 并行查询配置不当 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_worker_processes` = `64`
  - `max_parallel_workers` = `32`
  - `max_parallel_workers_per_gather` = `8`
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-09 | RC | 并行查询配置不当 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-09** → **OB-001**: 并行查询配置不当（max_parallel_workers_per_gather设置过高），导致优化器为大量中等规模查询生成并行全表扫描计划，每个并行工作进程都会发起独立的顺序扫描，显著增加了对基表的I/O读取总量。
- **OB-001** → **OB-002**: 大量并发执行的并行全表扫描，每个扫描都可能涉及排序或哈希聚合操作。由于work_mem配置未相应调整，每个并行工作进程分配到的内存不足以在内存中完成排序或哈希，导致大量临时文件（temp files）被写入磁盘的临时目录。
- **OB-002** → **OB-028**: 大量临时文件的并发写入操作，与并行全表扫描产生的数据页读取I/O叠加，超出了底层存储设备的I/O处理能力，导致磁盘I/O队列深度增加，平均等待时间（await）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA观察到数据库主节点所在服务器的磁盘平均等待时间（await）持续超过100ms，远高于正常基线（<10ms）。同时，业务侧反馈多个报表查询响应时间显著变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先登录数据库主节点，检查当前活跃会话和I/O相关系统视图，以定位高I/O负载的来源。

**观察到的现象**: OB-001, OB-002, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM dbe_perf.stat_all_tables ORDER BY seq_tup_read DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT query, plan FROM dbe_perf.statement_history WHERE query_start > now() - interval '10 minutes' AND query LIKE '%SELECT%' ORDER BY total_time DESC LIMIT 5;"
```

**关键发现**: 1. 发现大量活跃会话正在执行相似的报表查询，状态为‘active’。2. stat_database显示temp_files和temp_bytes在短时间内激增。3. stat_all_tables显示几个大表的seq_scan和seq_tup_read计数快速上升。4. statement_history中捕获到的执行计划显示，这些报表查询都使用了并行计划，并行度为8，且计划中包含‘Gather’节点和多个‘Seq Scan’工作进程。

**考虑的假设**: C4-RC-01, B1-RC-01
**排除的假设**: C, 4, -, R, C, -, 0, 1, （, 随, 机, 读, 负, 载, 突, 增, ）, ：, 检, 查, p, g, _, s, t, a, t, _, s, t, a, t, e, m, e, n, t, s, 发, 现, 高, 负, 载, 查, 询, 均, 为, 报, 表, 类, 分, 析, 查, 询, ，, 模, 式, 固, 定, ，, 非, 随, 机, 点, 查, 。, B, 1, -, R, C, -, 0, 1, （, 缺, 少, 必, 要, 索, 引, ）, ：, 检, 查, 相, 关, 表, 的, 索, 引, 情, 况, ，, 发, 现, 已, 有, 针, 对, 查, 询, 条, 件, 的, B, -, t, r, e, e, 索, 引, ，, 但, 执, 行, 计, 划, 显, 示, 优, 化, 器, 选, 择, 了, 并, 行, 全, 表, 扫, 描, 而, 非, 索, 引, 扫, 描, 。

### 根因确认 [T+20m]

DBA深入分析执行计划选择的原因，并检查并行查询相关配置。

**确认根因**: B1-RC-09
**证据**: 1. 执行 `gsql -d postgres -c 'SHOW max_parallel_workers_per_gather;'` 显示参数值为8。2. 结合之前捕获的执行计划，确认优化器为这些中等数据量（单表数千万行）的报表查询分配了最大并行度（8个worker）。3. 每个并行worker独立进行全表扫描和后续的排序/聚合，由于work_mem（4MB）配置较低，每个worker的排序操作都溢出到磁盘，产生了8倍的临时文件写入压力。4. 临时文件目录（`/data/gaussdb/tmp`）的I/O监控与系统级高await完全吻合。根本原因是max_parallel_workers_per_gather全局设置过高，未考虑具体查询的数据量和集群并发场景，导致大量并发查询触发高并行度，引发I/O资源争抢。

### 修复措施

临时降低并行度以缓解I/O压力，并制定长期优化策略。

**修复操作**:

- 在业务低峰期，通过gsql连接数据库，执行 `ALTER SYSTEM SET max_parallel_workers_per_gather TO 2;` 并 `SELECT pg_reload_conf();` 动态降低全局并行度。
- 观察磁盘I/O await指标和业务查询响应时间，确认已恢复正常。
- 建议开发团队对特定超大型表查询在语句级使用 `SET max_parallel_workers_per_gather = N;` 进行精细控制。
- 规划后续调整：根据服务器CPU核数和存储I/O能力，重新评估并设置合理的max_parallel_workers、max_parallel_workers_per_gather全局值，并适当增加work_mem以减少临时文件产生。
