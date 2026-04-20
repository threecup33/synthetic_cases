# 报表查询性能退化导致线程池饱和与连接排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `1024`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-02** → **OB-005**: 多个复杂报表查询因缺少索引和统计信息滞后，执行计划不佳，导致单条查询执行时间从秒级延长至数十分钟，长时间处于运行状态。
- **OB-005** → **OB-015**: 这些长时间运行的慢查询持续占用数据库工作线程（backend thread），导致活跃线程数迅速达到线程池配置的最大值（thread_pool_size）。
- **OB-015** → **OB-014**: 当所有工作线程都被慢查询占用后，新的客户端连接请求无法立即分配到工作线程，只能进入等待队列，形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用连接数据库时频繁出现连接超时或拒绝。应用日志中大量报错："FATAL: sorry, too many clients already" 或 "connection timeout"。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录其中一个CN节点，首先检查当前连接和线程状态。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_count FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SHOW thread_pool_size;"
```

**关键发现**: 发现活跃会话数（active_count）为1024，恰好等于thread_pool_size的配置值。大量会话状态为‘idle in transaction’或‘active’。

**考虑的假设**: B4-RC-01, B4-RC-04, B4-RC-02
**排除的假设**: B4-RC-01：线程池大小配置不足。排除原因：thread_pool_size=1024，max_connections=5000，配置比例合理，且历史峰值未超过800。, B4-RC-04：连接数超过线程池容量。排除原因：当前总连接数约1200，并未达到max_connections上限，且远未达到使线程池饱和的数量级。问题核心是活跃线程占满，而非连接数过多。

### 根因确认 [T+15m]

进一步分析占用线程的活跃会话正在执行什么操作。

**确认根因**: B4-RC-02
**证据**: 执行 `gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 10;"` 发现，超过80%的活跃线程都在执行相同的几个复杂报表查询，这些查询涉及多张大表的关联和聚合，且已运行超过30分钟。检查相关表的索引和统计信息（`\d+ table_name` 和 `SELECT last_analyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE relname='table_name';`），发现关键关联字段缺少索引，且统计信息严重滞后（n_mod_since_analyze数值巨大）。这导致优化器选择了低效的全表扫描和嵌套循环连接计划，使查询执行时间极长，长期占用工作线程。

### 修复措施

采取紧急措施缓解线程池压力，并根治慢查询问题。

**修复操作**:

- 1. 紧急操作：通过 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE state='active' AND query_start < now() - interval '30 min';` 终止部分长期运行的慢查询，释放线程池资源，恢复业务连接。
- 2. 优化分析：为识别出的报表查询所涉及的表的关键字段创建索引。
- 3. 更新统计信息：在业务低峰期，对相关表执行 `ANALYZE VERBOSE table_name;`。
- 4. 查询优化：与开发团队 review 报表SQL，考虑增加查询超时（statement_timeout）或改用物化视图。
- 5. 监控加固：将 `dbe_perf.session` 中长时间‘active’的查询纳入实时监控告警。
