# autovacuum进程CPU占用过高导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-03_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-03 — autovacuum进程CPU占用过高 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_attr` = `'16, 2, (nobind)'`
  - `autovacuum_max_workers` = `10`
  - `autovacuum_vacuum_cost_limit` = `2000`
  - `autovacuum_naptime` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-03 | RC | autovacuum进程CPU占用过高 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-03** → **OB-016**: autovacuum进程因清理大量死元组而持续进行全表扫描和索引清理，其多个工作进程并发执行，导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-015**: 高CPU使用率导致数据库处理请求的整体吞吐量下降，每个请求（包括业务查询和autovacuum自身）的执行时间变长，使得有限的线程池线程被长时间占用，无法及时释放。
- **OB-015** → **OB-014**: 当所有活跃线程都被长时间占用的请求（包括被autovacuum拖慢的业务查询）占满后，新到达的连接请求无法立即获得处理线程，只能在队列中等待，形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点连接池队列积压，大量应用连接请求超时或被拒绝。通过gsql连接数据库时响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库活跃会话和线程池状态。发现大量会话状态为'active'，且线程池活跃线程数已达上限，队列中有等待线程。

**观察到的现象**: OB-015, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY backend_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001' AND thread_name LIKE '%worker%';"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

**关键发现**: 1. pg_stat_activity显示大量业务查询处于'active'状态，但执行时间普遍较长。2. thread_wait_status显示所有worker线程均处于'active'状态，无空闲线程。3. 线程池配置为16个worker线程，已全部占用。

**考虑的假设**: B4-RC-01, B4-RC-02, C1-RC-02
**排除的假设**: B4-RC-01 (线程池大小配置不足)：当前配置16个worker，平时负载仅用5-6个，今日突增，非配置问题。, C1-RC-02 (高并发短查询CPU争抢)：检查发现活跃会话中并无异常高并发的短查询模式。

### 根因确认 [T+15m]

进一步排查系统资源使用情况和后台进程。通过操作系统命令发现数据库进程CPU使用率极高，且主要消耗来自多个autovacuum工作进程。检查数据库内autovacuum活动状态。

**执行的命令**:

```sql
top -c -p `head -1 /home/omm/data/dn_6001/postmaster.pid`
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE query LIKE '%autovacuum%' AND pid != pg_backend_pid();"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE 'autovacuum%' AND name IN ('autovacuum_max_workers', 'autovacuum_vacuum_cost_limit');"
```

**确认根因**: C1-RC-03
**证据**: 1. top命令显示，CPU使用率持续在95%以上，排名前五的进程均为`gaussdb: autovacuum worker process`。2. pg_stat_activity确认有多个autovacuum worker进程长时间运行，正在清理几张死元组数（n_dead_tup）超过百万的大表。3. 检查配置发现autovacuum_max_workers=10，autovacuum_vacuum_cost_limit=2000，意味着最多可有10个autovacuum进程同时高代价运行，与观察到的多个高CPU进程相符。根本原因是日终批量作业产生了海量死元组，触发了多个autovacuum worker同时进行高强度的清理工作。

### 修复措施

临时降低autovacuum的并发度和清理速度，为业务查询释放CPU资源；长远需优化批量作业，减少单次事务产生的死元组数量。

**修复操作**:

- 动态调整参数（会话级）：`gsql -d postgres -c 'SET autovacuum_vacuum_cost_limit = 200;'` 以降低单个autovacuum进程的I/O优先级，间接减少其CPU消耗。
- 动态调整参数（会话级）：`gsql -d postgres -c 'SET autovacuum_max_workers = 3;'` 以减少同时运行的autovacuum进程数。
- 对堆积最严重的表手动执行分批VACUUM：`gsql -d postgres -c 'VACUUM (VERBOSE, DISABLE_PAGE_SKIPPING) schema_name.table_name;'`
- 联系应用团队，将日终批量删除作业修改为分批提交（如每删除1000行提交一次），避免产生单个事务海量死元组。
