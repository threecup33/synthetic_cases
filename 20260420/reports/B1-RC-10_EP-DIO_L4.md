# 高并发连接与全表扫描叠加导致磁盘I/O等待激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `thread_pool_worker_limit` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-10** → **OB-018**: 应用端连接池配置过大，导致短时间内建立大量数据库连接并发执行查询，pg_stat_activity视图显示大量active状态会话。
- **OB-018** → **OB-015**: 并发活跃查询数量超过了数据库线程池（thread pool）配置的最大工作线程数，导致新请求进入队列等待，活跃线程数达到max_connections或thread_pool_worker_limit上限。
- **OB-015** → **OB-004**: 大量查询在队列中等待可用线程，即使获得线程的查询也因CPU和I/O资源争抢而执行缓慢，整体查询响应时间显著升高。
- **C1-RC-01** → **OB-001**: 由于应用查询模式或缺少索引，大量并发查询执行了全表扫描操作。
- **OB-001** → **OB-016**: 全表扫描是CPU密集型操作，大量并发全表扫描导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-031**: 高CPU使用率导致处理I/O请求的系统调用（如read/write）延迟增加，同时大量全表扫描产生密集的物理读I/O请求，两者叠加使得存储设备的平均读写延迟（await）显著上升。
- **OB-004** → **OB-031**: 查询响应时间升高部分原因是I/O等待，而I/O等待本身又因为大量并发查询对共享存储的随机访问而加剧了延迟，形成正反馈。
- **OB-031** → **OB-028**: 存储读写延迟的持续高位，在操作系统层面（如iostat）直接体现为磁盘I/O等待时间（await）持续偏高，这是用户可观测到的最终表象。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA使用gsql连接数据库，对慢查询中涉及的表执行`\d+ table_name`检查索引，并使用`EXPLAIN (ANALYZE, BUFFERS) SELECT ...`分析具体语句。发现相关查询已存在合适的B-tree索引，且执行计划在非高峰时段能正确使用索引。问题出现时，`dbe_perf.statement`视图显示相同的SQL在高峰时选择了全表扫描，原因是高并发下优化器出于成本考虑选择了并行全表扫描，而非索引扫描。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA检查`postgresql.conf`，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_catalog.pg_stat_all_tables`，相关表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内。进一步检查`dbe_perf.statement`中历史执行计划，未发现同一SQL的执行计划在近期发生突变（Plan Hash稳定）。统计信息是最新的，排除了因统计信息滞后导致优化器误选全表扫描的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点磁盘（数据盘）的I/O等待时间（await）持续超过200ms，阈值告警为50ms。同时，业务侧反馈多个应用接口响应超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录数据库主节点，首先使用iostat确认I/O await指标，并检查数据库当前状态。

**观察到的现象**: OB-028, OB-018

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: iostat显示数据盘await持续在150-300ms，%util接近100%。gsql查询显示active状态的会话数高达800+，远超平时水平（约100）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过检查索引和分析执行计划排除), B1-RC-02 (通过检查autoanalyze状态和统计信息时效性排除)

### 根因确认 [T+25m]

深入分析高并发下的资源使用情况和查询模式。

**确认根因**: B1-RC-10, C1-RC-01
**证据**: 1. 连接数过高：查询`SELECT count(*) FROM pg_stat_activity WHERE state='active';`结果持续在800以上，接近`max_connections`的16%。`dbe_perf.thread_wait_status`显示大量线程状态为`thread pool wait`，证明线程池资源饱和(OB-015)。
2. 大量全表扫描：查询`SELECT query, seq_scan FROM dbe_perf.statement ORDER BY seq_scan DESC LIMIT 10;`发现几个高频查询的seq_scan计数在短时间内暴增(OB-001)。结合`top`命令，数据库进程`gaussdb`的CPU使用率超过95%(OB-016)。
3. 因果汇聚：高连接数导致大量查询并发执行(OB-018 -> OB-015 -> OB-004)，其中许多查询执行全表扫描(C1-RC-01 -> OB-001 -> OB-016)。CPU高负载和大量物理I/O请求共同推高了存储延迟(OB-016/OB-004 -> OB-031)，最终表现为磁盘I/O等待率高(OB-028)。根本原因是应用发布后，新功能导致连接池配置被误调大，且该功能触发了一批未充分优化的全表扫描查询。

### 修复措施

采取临时限流和长期优化相结合的措施。

**修复操作**:

- 1. 紧急措施：通过应用侧动态降级，临时缩小连接池大小至正常水平。通过gsql在数据库端对识别出的几个最耗资源的全表扫描查询使用`pg_catalog.set_parameter('statement_mem_limit', '1MB')`进行单语句内存限制，并kill部分最老的活跃会话。
- 2. 优化措施：指导开发团队优化问题查询，对关键表增加覆盖索引或优化查询条件。调整应用连接池配置，并设置连接泄漏检测。
- 3. 配置调整：评估并适当调整`thread_pool_worker_limit`，并考虑对特定业务用户设置`max_user_connections`限制。
