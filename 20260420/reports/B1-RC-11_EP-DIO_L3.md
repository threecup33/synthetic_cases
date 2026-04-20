# 统计信息采样偏差引发全表扫描风暴导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-11_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-11 — 统计信息采样偏差致数据分布判断失真 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `default_statistics_target` = `100`
  - `autovacuum` = `on`
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-11 | RC | 统计信息采样偏差致数据分布判断失真 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-11** → **OB-001**: 优化器基于失真的统计信息（例如，对数据分布严重倾斜的列，采样未能捕捉到热点值），错误地低估了索引扫描的成本，选择了全表扫描作为执行计划。
- **OB-001** → **OB-004**: 全表扫描需要顺序读取大量数据页，相比索引扫描，其物理I/O量和CPU处理量显著增加，导致单个查询的响应时间变长。
- **OB-004** → **OB-018**: 大量查询响应时间变长，导致这些查询在pg_stat_activity视图中长时间处于‘active’状态，积压的慢查询占用了数据库连接和计算资源。
- **OB-018** → **OB-031**: 大量并发的全表扫描操作（Seq Scan）同时向存储系统发起密集的顺序读请求，超出了底层磁盘阵列的处理能力，导致平均I/O延迟（await）急剧上升。
- **OB-031** → **OB-028**: 存储读写延迟的突增直接反映在操作系统监控指标上，表现为磁盘I/O等待时间（await）持续处于高位，触发系统级告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA通过gsql连接到数据库，使用`\d+`命令检查了相关表结构，确认在查询条件列`user_id`上存在B-tree索引。进一步使用`EXPLAIN (ANALYZE, BUFFERS) SELECT ...`分析问题SQL，发现执行计划确实使用了索引扫描，但优化器错误地估计了返回行数（例如，估计返回100行，实际返回100万行），导致后续的嵌套循环连接成本估算错误，最终选择了全表扫描。这证明索引存在但未被有效利用，根因在于统计信息失真，而非索引缺失。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过200ms，远高于正常基线（<20ms）。同时，业务侧反馈多个核心查询接口响应缓慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录主节点服务器，首先使用`iostat -x 1`命令确认了磁盘await指标持续高位。随后连接到数据库，检查当前活动会话。

**观察到的现象**: OB-018, OB-004

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start LIMIT 20;"
```

**关键发现**: `iostat`显示sdb磁盘await高达250ms。`gsql`查询结果显示，有超过50个活跃会话，其执行的SQL语句模式高度相似，均涉及对`orders`表按`user_id`进行过滤和关联查询。这些查询已运行数分钟，状态为‘active’。

**考虑的假设**: B1-RC-01
**排除的假设**: B1-RC-01 (见red_herrings部分证据)

### 根因确认 [T+30m]

在排除索引缺失后，DBA深入分析问题SQL的执行计划及表统计信息。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT o.*, u.name FROM orders o JOIN users u ON o.user_id = u.id WHERE o.user_id = 123456789;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT tablename, attname, n_distinct, most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'orders' AND attname = 'user_id';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT user_id, COUNT(*) FROM orders GROUP BY user_id ORDER BY COUNT(*) DESC LIMIT 5;"
```

**确认根因**: B1-RC-11
**证据**: 1. `EXPLAIN`显示，对于`user_id=123456789`的查询，优化器估计返回`orders`表行数为~120行（使用索引扫描），但实际返回了超过80万行，巨大的估算错误导致优化器为后续的JOIN选择了低效的嵌套循环+全表扫描（Seq Scan on orders）。
2. 查询`pg_stats`发现，`orders.user_id`列的`n_distinct`值为-0.5（表示唯一值很多），`most_common_vals`列表中没有包含`123456789`这个值。
3. 直接查询表数据分布发现，`user_id=123456789`的记录数高达80万，占总表行数（约1亿）的0.8%，是一个显著的热点值。但统计信息采样（`default_statistics_target=100`）未能捕捉到这个热点值的真实频率，导致优化器严重低估了针对该值的查询结果集大小，进而选择了错误的执行计划。

### 修复措施

针对统计信息失真的问题，采取针对性更新统计信息的措施，并考虑调整长期策略。

**修复操作**:

- 对`orders`表使用增大采样比例的`ANALYZE`命令，以获取更准确的数据分布信息：`gsql -d postgres -c 'ANALYZE VERBOSE orders;'`
- 对于已知的特定热点列，考虑使用`ALTER TABLE ... ALTER COLUMN ... SET STATISTICS`提高该列的统计信息目标值，例如：`ALTER TABLE orders ALTER COLUMN user_id SET STATISTICS 1000;` 然后再次执行`ANALYZE`。
- 观察执行计划是否恢复正常（使用索引扫描且行数估算准确），以及磁盘I/O等待指标是否回落。
- 评估在业务代码中对该类热点查询使用执行计划绑定（Plan Guide）的可行性，以规避统计信息瞬时波动的影响。
