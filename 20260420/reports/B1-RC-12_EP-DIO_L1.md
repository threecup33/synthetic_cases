# 核心报表查询Hint失效引发全表扫描，导致磁盘I/O等待率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_hint` = `on`
  - `enable_force_vector_engine` = `off`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 核心报表查询语句中用于强制使用索引的Hint（/*+ indexscan(tbl idx_name) */）因数据库版本升级或参数变更而失效，导致优化器忽略了Hint，为查询选择了全表扫描的执行计划。
- **OB-001** → **OB-028**: 全表扫描需要顺序读取目标表的全部数据页，产生大量物理I/O。当多个此类查询并发执行时，磁盘I/O请求队列迅速积压，导致I/O等待时间（await）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过50ms，且磁盘使用率（util%）接近100%。业务侧反馈核心报表查询响应时间从平时的秒级变为分钟级。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主节点，首先使用iostat确认磁盘I/O等待高，然后通过gsql连接数据库，查询当前活跃会话。发现多个会话正在执行同一个报表查询，状态为‘active’，且运行时间已超过5分钟。

**观察到的现象**: OB-005, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND query LIKE '%report_daily_summary%' ORDER BY query_start;"
```

**关键发现**: iostat显示磁盘await高达80ms，util%为99%。数据库会话查询显示有8个相同的报表查询语句长时间运行。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-10
**排除的假设**: B1-RC-01（缺少必要索引）：检查目标表report_data，确认存在复合索引idx_report_date_type。, B1-RC-04（work_mem不足致磁盘排序）：查询计划中未观察到明显的排序或Hash溢出到临时文件。, B1-RC-10（连接数过高致资源争抢）：当前总连接数（select count(*) from dbe_perf.session）为120，远低于max_connections(1000)，且CPU使用率正常，排除单纯资源争抢。

### 根因确认 [T+15m]

对其中一个长时间运行的会话PID（例如12345）获取其执行计划。发现计划中并未使用预期的索引idx_report_date_type，而是对report_data表进行了全表扫描。检查SQL文本，发现其中包含了Hint /*+ indexscan(report_data idx_report_date_type) */。进一步检查数据库参数和版本，确认Hint功能已开启（enable_hint=on）。怀疑Hint因某种原因失效。通过explain命令单独分析该SQL，并与历史正常执行计划（从运维记录中获取）对比，确认优化器当前忽略了Hint。

**确认根因**: B1-RC-12
**证据**: 1. 执行 `gsql -d postgres -c 'explain (analyze, costs off) /*+ indexscan(report_data idx_report_date_type) */ SELECT ... FROM report_data WHERE ...;'` 显示执行计划为 `Seq Scan on report_data`。
2. 对比一个月前的执行计划备份，相同的SQL（含相同Hint）当时显示为 `Index Scan using idx_report_date_type on report_data`。
3. 检查近期变更记录，发现一周前数据库参数 `enable_force_vector_engine` 从 `on` 改为 `off` 以解决另一个兼容性问题，此参数变更可能影响了特定Hint在混合负载下的解析与生效逻辑。

### 修复措施

临时规避：通过gsql终止当前所有运行缓慢的报表查询会话，并通知业务方暂时避免高峰时段并发执行该报表。根本解决：
1. 联系开发团队，审查并重写该SQL语句，移除可能失效的旧版Hint语法，改用更稳定的Plan guide（如通过dbe_perf.create_plan_guide）或优化查询条件。
2. 在测试环境验证新SQL的执行计划，确保其能稳定使用索引。
3. 将修复后的SQL部署至生产环境。
4. 建立SQL执行计划基线监控，对核心查询的执行计划变化进行告警。

**修复操作**:

- SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE query LIKE '%report_daily_summary%' AND state='active';
- 与开发团队协作，将SQL Hint修改为：`/*+ indexscan(report_data(idx_report_date_type)) */` （使用括号明确语法）并在测试环境验证。
- 在测试环境创建Plan guide作为备用方案：`SELECT dbe_perf.create_plan_guide('guide_report_fix', 'SELECT ... FROM report_data WHERE ...', 'INDEX(report_data idx_report_date_type)');`
- 部署验证后的SQL到生产环境，并观察磁盘I/O指标恢复正常。
