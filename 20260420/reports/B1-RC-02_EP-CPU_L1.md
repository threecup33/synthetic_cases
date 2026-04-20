# 因autoanalyze禁用导致统计信息滞后，引发全表扫描风暴及CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `autovacuum` = `on`
  - `autoanalyze` = `off`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-02** → **OB-001**: 由于autoanalyze被禁用，核心业务表在经历大量数据变更后，统计信息严重滞后。优化器基于过时的统计信息（例如，认为表很小）错误地选择了全表扫描的执行计划，而实际上应该使用索引扫描。
- **OB-001** → **OB-016**: 大量并发查询错误地选择了全表扫描计划，导致需要顺序读取海量数据页并进行过滤。这种高强度的顺序I/O和CPU密集型的数据处理操作，使得数据库进程的CPU使用率持续处于高位，系统负载急剧上升。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务侧反馈多个核心查询响应时间显著变慢。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

登录主节点，首先使用gsql连接数据库，检查当前活跃会话和资源消耗情况。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, query_start, query FROM dbe_perf.session_stat WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start DESC LIMIT 10;"
```

```sql
top -c -u gaussdb -n 1 | head -20
```

**关键发现**: 发现大量活跃会话（约50个）正在执行相同的几个业务查询，状态为‘active’，且无锁等待。top命令显示多个gaussdb进程CPU占用率接近100%。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C, 1, -, R, C, -, 0, 1, （, 大, 量, 并, 发, 全, 表, 扫, 描, ）, ：, 观, 察, 到, 大, 量, 相, 同, 查, 询, ，, 但, 需, 要, 确, 认, 执, 行, 计, 划, 。, C, 1, -, R, C, -, 0, 2, （, 高, 并, 发, 短, 查, 询, ）, ：, 查, 询, 并, 非, 短, 查, 询, ，, 执, 行, 时, 间, 已, 变, 长, ，, 且, C, P, U, 消, 耗, 模, 式, 更, 符, 合, 长, 时, 计, 算, 。

### 根因确认 [T+25m]

进一步分析问题查询的执行计划，并检查相关表的统计信息状态。

**确认根因**: B1-RC-02
**证据**: 1. 对其中一个高CPU消耗的查询执行EXPLAIN ANALYZE，发现优化器对关键的大表（`orders`，实际大小约50GB）选择了全表扫描（Seq Scan），而该表在`order_date`列上存在索引。
2. 检查`orders`表的统计信息：`SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE tablename = 'orders';` 结果显示`last_analyze`和`last_autoanalyze`均为NULL，`n_mod_since_analyze`高达数千万。
3. 检查数据库参数：`gsql -d postgres -c 'SHOW autoanalyze;'` 返回结果为`off`。
4. 手动对该表执行`ANALYZE orders;`后，再次解释同一查询，执行计划变为高效的索引扫描（Index Scan）。业务查询响应时间立即恢复正常，系统CPU使用率在几分钟内回落至正常水平（<30%）。

### 修复措施

根本原因是`autoanalyze`参数被错误地设置为`off`，导致表在经历大规模数据导入和更新后，统计信息未及时更新，优化器无法生成正确的执行计划。

**修复操作**:

- 1. 立即修改数据库参数，启用autoanalyze：`gsql -d postgres -c "ALTER SYSTEM SET autoanalyze = 'on';"`，并执行`SELECT pg_reload_conf();`使配置生效。
- 2. 对受影响的几个核心大表（包括`orders`, `customers`, `items`）立即执行手动`ANALYZE`操作，以快速纠正当前问题。
- 3. 审查并调整`autovacuum_analyze_threshold`和`autovacuum_analyze_scale_factor`参数，为高频更新的大表设置更积极的analyze阈值。
- 4. 将`autoanalyze`参数的配置纳入运维基线检查清单，防止类似误配置再次发生。
