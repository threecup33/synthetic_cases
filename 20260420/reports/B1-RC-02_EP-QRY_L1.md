# 因autoanalyze阈值过高导致统计信息滞后，引发核心业务查询性能突降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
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
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `1000000`
  - `autovacuum_analyze_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-02** → **OB-006**: autoanalyze被禁用或触发阈值（autovacuum_analyze_threshold）设置过高，导致表数据发生大量变更后，系统未能自动触发ANALYZE操作来更新表的统计信息，使得pg_stat_all_tables中的last_analyze时间戳严重滞后于当前时间。
- **OB-006** → **OB-004**: 优化器基于严重滞后的统计信息（如行数、数据分布）生成错误的执行计划，例如对数据量已增长数倍的大表错误地选择了全表扫描或选择了不合适的连接顺序，导致查询执行时间从毫秒级骤增至分钟级。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，核心报表查询超时（原执行时间约200ms，现超过30s未返回）。通过gsql连接到主库，在pg_stat_activity中观察到该查询状态为‘active’，且已运行超过1分钟，CPU和I/O使用率正常，但无进展。

**观察到的现象**: OB-004, OB-005

### 排查过程 [T+10m]

首先怀疑是锁等待或资源争抢。检查锁信息和系统负载。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, now() - xact_start AS duration FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%report_summary%';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE relation = 'report_summary'::regclass;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'wait';"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 查询进程未等待任何锁（granted=true），wait_events视图无相关等待事件。系统整体CPU使用率约30%，load average为2（4核机器），无显著资源瓶颈。排除锁等待和瞬时资源争抢。

**考虑的假设**: B2-RC-01, B1-RC-10
**排除的假设**: B2-RC-01（锁等待）：未发现相关锁等待；B1-RC-10（连接数过高）：活跃连接数在正常范围内（<50）。

### 排查过程 [T+25m]

转向分析SQL执行计划。获取慢查询的当前执行计划，并与历史正常计划对比。

**观察到的现象**: OB-006, OB-001

**执行的命令**:

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM report_summary WHERE biz_date BETWEEN '2024-01-01' AND '2024-01-31' AND region_id = 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_tup_ins, n_tup_upd, n_tup_del FROM pg_stat_all_tables WHERE relname = 'report_summary';"
```

```sql
gsql -d postgres -c "SELECT relname, reltuples, relpages FROM pg_class WHERE relname = 'report_summary';"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM report_summary WHERE biz_date BETWEEN '2024-01-01' AND '2024-01-31';"
```

**关键发现**: 1. 执行计划显示优化器预估返回1万行（实际执行返回50万行），并因此选择了全表扫描而非索引扫描。2. pg_stat_all_tables显示last_autoanalyze时间为7天前，而自那以后该表插入了约200万行数据（n_tup_ins大幅增长）。3. pg_class中的reltuples值（表预估行数）仍为7天前的旧值100万行，远低于实际行数（约1200万行）。

**考虑的假设**: B1-RC-01, B1-RC-11
**排除的假设**: B1-RC-01（缺少索引）：表上存在(biz_date, region_id)复合索引，计划显示可用但未被选择。B1-RC-11（统计信息采样偏差）：问题在于统计信息完全未更新，而非更新后的采样偏差。

### 根因确认 [T+40m]

检查autoanalyze相关配置，确认其为何未在表数据大量变更后触发。

**执行的命令**:

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SHOW autovacuum_analyze_threshold;"
```

```sql
gsql -d postgres -c "SHOW autovacuum_analyze_scale_factor;"
```

```sql
gsql -d postgres -c "SELECT relname, n_tup_ins+n_tup_upd+n_tup_del as changes_since_analyze FROM pg_stat_all_tables WHERE relname = 'report_summary';"
```

**确认根因**: B1-RC-02
**证据**: 1. autovacuum=on，但autovacuum_analyze_threshold设置为1000000，autovacuum_analyze_scale_factor为0.2。2. 触发autoanalyze的公式为：changes > threshold + scale_factor * reltuples。使用滞后的reltuples(100万)计算：阈值 = 1,000,000 + 0.2 * 1,000,000 = 1,200,000。3. 查询显示自上次analyze后，该表变更行数(changes_since_analyze)约为200万，但此计算基于滞后的统计信息，实际可能不准确。关键点在于，由于初始阈值设置过高（100万），且表基数增长后，基于旧reltuples计算的阈值仍然过高，导致系统认为变更量未达到触发条件，因此长期未自动更新统计信息。

### 修复措施

立即手动更新统计信息以恢复业务，并调整autoanalyze配置参数防止复发。

**修复操作**:

- 在业务低峰期，对关键大表执行手动分析：gsql -d postgres -c "ANALYZE VERBOSE report_summary;"
- 调整实例级autoanalyze触发阈值，降低灵敏度：gsql -d postgres -c "ALTER SYSTEM SET autovacuum_analyze_threshold = 50000;"
- 重新加载配置：gsql -d postgres -c "SELECT pg_reload_conf();"
- 验证配置生效及统计信息更新：gsql -d postgres -c "SELECT last_autoanalyze FROM pg_stat_all_tables WHERE relname='report_summary';"
- 监控后续查询计划是否恢复使用索引，执行时间是否恢复正常。
