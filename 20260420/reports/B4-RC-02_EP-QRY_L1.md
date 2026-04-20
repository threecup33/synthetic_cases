# 报表查询并发激增致线程池耗尽，引发业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `16, 2, (nobind)`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个并发执行的复杂报表查询（涉及多张大表关联和聚合）执行时间长达数分钟，这些查询持续占用数据库线程池中的工作线程，导致活跃线程数迅速达到线程池配置的最大值。
- **OB-015** → **OB-004**: 当活跃线程数达到配置上限后，线程池无法分配新的线程来处理新到达的查询请求。新查询必须排队等待，直到有线程被释放。这种排队等待直接导致了应用端感知的查询响应时间（RT）从正常的毫秒级飙升至数秒甚至数十秒。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控系统触发大量业务查询超时告警，应用日志显示多个核心服务的数据库查询响应时间（P99）从平时的50ms内异常升高至5秒以上，部分接口完全超时失败。DBA收到应用团队紧急投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到协调节点（CN），使用gsql连接数据库，检查当前活动会话和系统负载。

**观察到的现象**: OB-015, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%thread%';"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task | awk '{print $1}'`
```

**关键发现**: 1. `session`视图显示大量会话状态为'active'。2. 活跃的查询多为来自报表系统的复杂SELECT语句，涉及多张大表的JOIN和GROUP BY。3. 参数`thread_pool_attr`配置为'16,2'，意味着线程池总大小为16。4. 操作系统层面观察到与`thread_pool_attr`配置数量接近的数据库进程线程处于高CPU运行状态。

**考虑的假设**: B1-RC-01, C1-RC-01, B4-RC-02
**排除的假设**: B1-RC-01 (缺少必要索引): 通过`EXPLAIN`分析几个慢查询，发现执行计划中已使用了索引，并非全表扫描。, C1-RC-01 (大量并发全表扫描): 系统整体CPU使用率约为70%，未持续超过90%，且`pg_stat_activity`中未观察到大量Seq Scan。

### 根因确认 [T+15m]

进一步分析线程池状态和查询排队情况，确认根因。

**确认根因**: B4-RC-02
**证据**: 执行命令 `gsql -d postgres -p 25308 -c \"SELECT count(*) FROM dbe_perf.thread_wait_status WHERE tid NOT IN (SELECT tid FROM dbe_perf.session);\"` 发现有查询在排队等待线程。结合之前观察到的16个活跃线程都在执行来自同一报表应用的复杂长查询（执行时间均超过3分钟），而业务应用的简单查询（原本应在毫秒内返回）在`session`视图中显示为`idle in transaction`或`idle`，但应用端却报告超时。这证实了线程池所有工作线程被少数几个长耗时报表查询长期独占，导致后续大量快速业务查询无法获取执行资源而排队，整体响应时间恶化。

### 修复措施

采取临时限流和长期优化策略。

**修复操作**:

- 1. 紧急联系报表系统负责人，临时停止部分并发报表任务，释放线程池资源。
- 2. 在CN上为报表用户创建资源池（Resource Pool），限制其最大并发数：`CREATE RESOURCE POOL report_pool WITH (max_dop=4);` 并关联用户。
- 3. 优化问题报表查询的SQL，例如增加更有效的过滤条件、优化JOIN顺序、审查索引有效性。
- 4. 评估业务峰值，规划调整`thread_pool_attr`参数或使用`CREATE RESOURCE POOL`进行更精细化的负载隔离。
