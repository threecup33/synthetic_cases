# 报表系统上线后大量并发复杂查询导致CPU资源耗尽，业务查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `cpu_processor` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-05** → **OB-016**: 多个并发查询同时执行包含大量排序（ORDER BY）和聚合（GROUP BY）的操作，这些操作在内存中进行时需要大量CPU资源进行数据比较、哈希计算和排序，导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-004**: CPU资源被大量排序/聚合计算耗尽，导致其他正常查询（包括这些复杂查询本身）无法及时获得CPU时间片，执行时间被显著拉长，整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，称新上线的报表系统查询响应时间从平时的秒级飙升至分钟级，部分前端页面超时。通过gsql连接数据库，执行简单查询也感觉卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库负载和等待事件，排除锁等待和I/O问题。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_stat ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/task/ | awk '{print $1}'`
```

**关键发现**: 发现大量活跃会话（state='active'）正在执行包含复杂ORDER BY和GROUP BY的查询，等待事件多为NULL（表示在CPU上运行）。session_cpu_stat显示多个会话CPU时间消耗很高。操作系统top命令显示gaussdb进程CPU使用率持续在95%以上，load average达到25（远超16核CPU）。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-05
**排除的假设**: C1-RC-01 (大量并发全表扫描)：通过检查执行计划（EXPLAIN ANALYZE），发现慢查询主要耗时在Sort和HashAggregate节点，且大部分访问都使用了索引，并非全表扫描。, C1-RC-02 (高并发短查询CPU争抢)：观察到的慢查询执行时间都较长（数十秒），并非短查询，且查询文本复杂，不符合短查询特征。

### 根因确认 [T+15m]

进一步分析具体查询和资源使用模式，确认根因。

**确认根因**: C1-RC-05
**证据**: 1. 使用gsql查询dbe_perf.statement，统计当前和历史慢查询模板：`SELECT query, calls, total_time, mean_time FROM dbe_perf.statement WHERE mean_time > 10000 ORDER BY total_time DESC LIMIT 10;` 发现排名靠前的都是包含多字段排序和大数据量分组的报表查询。
2. 与应用团队确认，报表系统刚上线，多个后台任务和用户同时触发这些复杂查询，并发数约30+。
3. 结合之前观察到的CPU使用率(OB-016)和load average(OB-017)极高，且等待事件主要为CPU，确认是大量复杂排序/聚合操作并发执行，耗尽了CPU资源，导致查询排队，响应时间升高(OB-004)。

### 修复措施

临时限制并发，长期优化查询与资源管理。

**修复操作**:

- 1. 与应用团队协调，临时调整报表系统任务调度，错峰执行复杂报表查询，降低并发度。
- 2. 建议开发人员对部分超大规模报表进行分页或数据预汇总优化，减少单次查询计算量。
- 3. 评估并调整数据库资源管理（Resource Manager）配置，对报表类查询设置独立的资源池和并发控制，避免其耗尽整体CPU资源影响核心交易。
- 4. 监控调整后效果：CPU使用率回落至60%以下，报表查询平均响应时间恢复至可接受范围。
