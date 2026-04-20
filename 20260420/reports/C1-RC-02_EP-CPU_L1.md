# 业务高峰期间突发大量短查询导致数据库CPU持续满载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `thread_pool_attr` = `'64,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-02** → **OB-018**: 业务应用突发大量短查询请求，每个查询都快速执行并返回，导致数据库连接池中同时存在大量活跃（active）会话，这些会话都在执行查询逻辑，消耗CPU资源。
- **OB-018** → **OB-016**: 大量活跃查询并发执行，每个查询都需要进行解析、优化、执行等CPU密集型操作。当并发查询数超过CPU核心的并行处理能力时，CPU时间片被大量争抢，导致系统整体CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先通过操作系统命令确认CPU使用情况，然后连接到数据库检查当前活动会话。

**观察到的现象**: OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 26000 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name NOT LIKE '%gaussdb%' GROUP BY state;"
```

**关键发现**: 1. top命令显示gaussdb进程CPU占用率极高。2. 数据库查询显示有超过500个会话处于‘active’状态，远超平时水平（约50个）。

**考虑的假设**: C1-RC-01, C1-RC-03, C1-RC-02
**排除的假设**: C1-RC-01：检查pg_stat_statements视图，未发现大量全表扫描的慢查询。C1-RC-03：检查autovacuum相关进程，其CPU占用率正常。

### 根因确认 [T+15m]

进一步分析活动会话的查询内容，并与业务侧沟通确认。

**确认根因**: C1-RC-02
**证据**: 1. 执行 `gsql -c "SELECT query FROM dbe_perf.session_stat_activity WHERE state='active' LIMIT 10;"` 发现大量结构相同、参数不同的简单SELECT语句（如 `SELECT * FROM user_profile WHERE user_id = $1`）。2. 业务侧确认，在告警时间段内启动了新的营销活动，导致用户信息查询接口调用量激增10倍。3. 每个查询执行时间很短（<10ms），但并发量巨大，导致CPU资源被瞬间打满。

### 修复措施

与业务开发协调，实施短期缓解和长期优化。

**修复操作**:

- 1. 短期：建议业务侧对查询接口增加限流或使用缓存（如Redis），降低对数据库的直接冲击。
- 2. 长期：评估并优化数据库连接池配置，考虑对高频查询表增加更合适的索引（虽然查询本身有索引，但高并发下索引查找也消耗CPU），并规划数据库资源扩容。
