# 大量并发全表扫描导致CPU过载与线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2, (nobind)'`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 应用端多个并发会话同时执行未使用索引的查询，导致数据库执行计划中大量出现全表扫描操作。
- **OB-001** → **OB-016**: 全表扫描需要顺序读取数据页的所有行，是CPU密集型操作。大量并发全表扫描导致数据库进程（backend）和内核（page cache）的CPU使用率急剧上升。
- **OB-016** → **OB-017**: 高CPU使用率导致大量进程处于可运行状态（R状态），排队等待CPU时间片，系统负载平均值（load average）因此持续超过物理CPU核心数。
- **OB-017** → **OB-004**: 高系统负载导致CPU调度延迟增加，每个查询获取CPU时间片的时间变长，整体执行时间显著增加，表现为查询响应时间异常升高。
- **OB-004** → **OB-014**: 查询执行时间变长，导致每个活跃会话占用线程池中工作线程的时间增加。当新连接请求到达时，由于没有空闲工作线程可用，连接请求被放入队列等待，形成线程池队列积压。

## 误导假设

### 假设 1: C1-RC-02 — 高并发短查询CPU争抢

- 支持该假设的 OB: OB-016, OB-017, OB-014
- 排除证据: 通过查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，发现活跃会话中执行的SQL语句执行时间（`duration`）普遍较长（>10秒），且 `query` 字段显示多为对大表的复杂条件查询，不符合‘短查询’特征。同时，`pg_stat_statements` 视图显示 `mean_exec_time` 和 `total_exec_time` 最高的语句均为扫描行数巨大的查询，而非大量简单点查。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示应用连接数据库失败，错误信息为“connection timeout”。登录数据库主节点，使用 `gsql` 连接时也感觉响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库连接和线程池状态。

**观察到的现象**: OB-014, OB-015, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%' AND status = 'pending';"
```

```sql
top -H -p `head -1 /gaussdb/data/db1/postmaster.pid`
```

**关键发现**: 1. `pg_stat_activity` 显示大量会话状态为 ‘active’。2. `thread_wait_status` 显示有数十个 worker 线程状态为 ‘pending’，证实线程池队列积压。3. `top` 命令显示多个 `gaussdb` 后端进程CPU使用率接近100%，系统整体 `load average` 达到 32（机器为16核）。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-02：通过分析活跃会话的SQL文本和执行时间，排除了高并发短查询的可能性。

### 根因确认 [T+15m]

深入分析具体是什么SQL消耗了大量CPU资源。

**确认根因**: C1-RC-01
**证据**: 执行 `gsql -d postgres -c "SELECT query, calls, total_exec_time, mean_exec_time, rows FROM dbe_perf.statement ORDER BY total_exec_time DESC LIMIT 10;"`，发现排名靠前的几条SQL均为对百万级大表的 `SELECT ... WHERE non_indexed_column = ?` 查询，且执行计划（通过 `EXPLAIN ANALYZE` 验证）显示为 `Seq Scan`。同时，检查 `pg_stat_user_tables` 发现相关表的 `seq_scan` 计数在告警期间急剧上升，而 `idx_scan` 增长缓慢。结合应用日志，确认在告警时间点有批量任务启动，并发执行了大量此类查询。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 1. 紧急联系应用方，暂停触发问题的批量任务。
- 2. 对问题查询中 `WHERE` 条件涉及的 `non_indexed_column` 字段创建索引：`CREATE INDEX CONCURRENTLY idx_table_column ON target_table(non_indexed_column);`。
- 3. 建议应用优化查询逻辑，避免在高峰时段发起大量全表扫描查询。
- 4. 观察线程池队列清空，CPU使用率和负载恢复正常。
