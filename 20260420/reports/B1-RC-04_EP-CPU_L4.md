# work_mem不足与高并发查询共同导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `4MB`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem配置过低（4MB），当复杂查询（如多表JOIN、大结果集排序）需要的内存超过此限制时，排序和Hash操作无法在内存中完成，被迫使用磁盘临时文件。
- **OB-002** → **OB-028**: 大量并发查询同时进行磁盘排序，产生密集的临时文件读写I/O，导致磁盘I/O队列堆积，await指标持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）高，导致每个查询的物理I/O操作耗时显著增加，整体查询响应时间变慢。
- **OB-004** → **OB-005**: 查询响应时间变慢，导致单个查询执行时间拉长，在并发场景下，大量查询长时间处于‘active’的running状态，看起来无进展。
- **OB-005** → **OB-018**: 大量查询长时间running不结束，持续占用数据库连接和后台进程，导致pg_stat_activity中active状态的查询数量激增。
- **C1-RC-02** → **OB-018**: 业务高峰时段，应用端发起大量短查询（如点查、简单聚合），这些查询本身执行快，但并发数极高，瞬间产生大量活跃会话。
- **OB-018** → **OB-017**: pg_stat_activity中大量active查询意味着操作系统上有大量并发的数据库进程/线程处于可运行状态，争抢CPU时间片，导致系统负载(load average)超过CPU物理核数。
- **OB-017** → **OB-016**: 系统负载过高，意味着有大量进程在CPU就绪队列中等待调度。CPU需要频繁进行上下文切换以处理这些进程，其用于执行用户态和内核态代码的时间占比持续处于高位，导致CPU使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 通过gsql连接数据库，使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询语句的执行计划。发现关键查询（如`SELECT ... FROM orders o JOIN customers c ON o.cust_id=c.id WHERE o.region='EAST' ORDER BY o.order_date DESC LIMIT 100`）已经使用了`orders(region, order_date)`和`customers(id)`上的索引进行索引扫描（Index Scan）和嵌套循环连接（Nested Loop），并未出现全表扫描（Seq Scan）。因此，性能问题并非由缺少索引导致。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003, OB-004
- 排除证据: 检查数据库配置`gs_guc check -c autovacuum -c autovacuum_analyze_threshold -I`，确认`autovacuum`和`autovacuum_analyze`均为`on`，阈值配置合理。查询`pg_stat_user_tables`视图，确认相关业务表（如`orders`, `customers`）的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，且`n_mod_since_analyze`远未达到触发阈值。统计信息是最新的，排除了因统计信息滞后导致执行计划突变的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。同时，业务侧反馈多个核心交易页面响应缓慢，部分查询超时。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录数据库主节点，首先进行系统层面和数据库层面的快速检查。

**观察到的现象**: OB-017, OB-028, OB-018

**执行的命令**:

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/pid`
```

```sql
iostat -x 1
```

```sql
gsql -p 5432 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: 1. 系统load average达到48（机器为32核）。2. iostat显示数据盘`/dev/sdb`的`await`指标持续在100ms以上，`%util`接近100%。3. 数据库中有超过300个活跃（active）查询。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过执行计划分析排除), B1-RC-02 (通过检查autovacuum配置和统计信息时间排除)

### 根因确认 [T+25m]

深入分析活跃会话和I/O来源。检查慢查询和临时文件生成情况。

**执行的命令**:

```sql
gsql -p 5432 -c "SELECT query, pid, now()-query_start as duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -p 5432 -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='myapp';"
```

```sql
gsql -p 5432 -c "SHOW work_mem;"
```

**确认根因**: B1-RC-04, C1-RC-02
**证据**: 1. 发现多个长时间运行的活跃查询涉及多表JOIN和`ORDER BY ... LIMIT N`操作。2. `pg_stat_database`显示`temp_files`和`temp_bytes`在告警期间急剧增长。3. `work_mem`参数仅为4MB，对于当前的查询负载明显不足。4. 同时，`pg_stat_activity`中还存在大量执行时间短（几毫秒）但并发度极高的简单查询。结论：根因是`work_mem`配置过低导致复杂查询频繁进行磁盘排序（B1-RC-04），与业务高峰期的超高并发短查询（C1-RC-02）共同作用，引发了I/O瓶颈和高系统负载，最终表现为CPU饱和。

### 修复措施

采取临时调整和长期优化措施。

**修复操作**:

- 1. 临时措施：在业务低峰期，通过`gs_guc set -Z datanode -N all -I all -c 'work_mem=32MB'`动态调整work_mem参数，并重启实例生效。
- 2. 应用优化：与开发团队协作，对产生大量临时文件的复杂查询进行优化，考虑增加索引或改写SQL。
- 3. 资源规划：评估并调整线程池配置，对短查询和长查询进行资源隔离。
- 4. 容量评估：根据业务增长趋势，规划硬件升级或读写分离架构。
