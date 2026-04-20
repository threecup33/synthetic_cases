# 数据库升级后关键查询计划突变引发磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-14_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-14 — 优化器跨版本行为变更 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.1.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `effective_cache_size` = `96GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-14 | RC | 优化器跨版本行为变更 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-14** → **OB-001**: 数据库从 openGauss 5.0.0 升级到 5.1.0 后，优化器对于特定多表关联查询的成本估算模型发生变更，错误地低估了索引扫描的成本，导致原本使用索引的查询计划被放弃，转而选择了全表扫描。
- **OB-001** → **OB-028**: 关键业务查询计划变为全表扫描后，需要从磁盘读取大量数据页，导致物理I/O请求量激增，超过了存储子系统的处理能力，进而引发I/O队列堆积和等待时间（await）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过100ms，且磁盘使用率（util%）接近100%。业务侧反馈多个关键报表查询响应时间从秒级骤增至分钟级，部分查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主节点，首先使用操作系统命令（iostat）确认磁盘I/O压力来源是数据库进程。然后连接到数据库，使用gsql查询当前活跃会话和慢SQL。发现多个长时间运行的会话正在执行同一个复杂的多表关联报表查询。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, query_start, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start DESC LIMIT 10;"
```

**关键发现**: 确认高I/O等待是由多个并发执行的相同报表查询引起。这些查询的执行时间异常长。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-04, C4-RC-01
**排除的假设**: B1-RC-01（缺少索引）：检查相关表，发现查询涉及的关联字段上已存在复合索引。, B1-RC-02（统计信息滞后）：手动执行ANALYZE后，查询性能无改善。, B1-RC-04（work_mem不足）：查询计划未显示大量临时文件生成。, C4-RC-01（随机读负载突增）：负载模式未变，是特定查询变慢。

### 根因确认 [T+30m]

获取问题查询的当前执行计划，并与一周前的历史计划（从运维记录中获取）进行对比。发现计划发生了根本性变化：从高效的“Nested Loop + Index Scan”变成了“Hash Join + Seq Scan”。进一步检查，发现数据库在一周前从 openGauss 5.0.0 升级到了 5.1.0。查阅5.1.0的Release Notes和已知问题列表，发现优化器在多表关联成本估算方面有调整，可能导致特定场景下误选全表扫描。通过设置优化器参数（如`enable_seqscan=off`）临时验证，查询立即恢复使用索引，执行时间和I/O压力骤降。

**确认根因**: B1-RC-14
**证据**: 1. 对比升级前后的执行计划，确认计划从索引扫描突变为全表扫描。2. 数据库版本从5.0.0升级至5.1.0。3. 通过禁用全表扫描（`set enable_seqscan=off`）后，查询性能立即恢复正常，I/O等待消失，证实了当前计划选择的错误性。

### 修复措施

采取临时规避措施和长期解决方案。

**修复操作**:

- 1. 临时方案：在业务应用连接字符串或会话级别为受影响的查询设置 `set enable_seqscan=off`，强制优化器避免选择全表扫描。
- 2. 长期方案：向openGauss社区提交Bug报告。同时，考虑使用Plan Hint（如`/*+ IndexScan(table_name index_name) */`）在SQL中固定最优执行计划，避免受优化器版本变更影响。
- 3. 将此次案例纳入版本升级检查清单，未来升级后需对比核心业务SQL的执行计划。
