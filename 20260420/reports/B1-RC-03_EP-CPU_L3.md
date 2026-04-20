# 因autovacuum禁用导致表膨胀引发全表扫描，最终致使CPU和I/O过载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-03 — autovacuum被禁用或配置不当 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `off`
  - `autovacuum_max_workers` = `0`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-03** → **OB-007**: autovacuum进程因配置不当（如autovacuum_max_workers=0）被禁用，无法自动清理UPDATE/DELETE操作产生的死元组，导致死元组在表中持续累积，比例超过阈值。
- **OB-007** → **OB-001**: 表中死元组比例过高，导致表的实际有效数据密度降低。当查询需要扫描该表时，即使存在索引，优化器也可能因为估算的扫描行数（包含大量无效死元组）过高而选择全表扫描，以避免大量随机I/O。
- **OB-001** → **OB-028**: 大量并发查询执行全表扫描，产生密集的顺序读I/O请求，超出底层存储（如HDD或SATA SSD）的处理能力，导致I/O队列堆积，磁盘await时间持续升高。
- **OB-028** → **OB-017**: 高I/O等待导致大量数据库进程（backend）和OS进程阻塞在I/O系统调用上，处于不可中断睡眠（D状态）的进程增多，这些进程计入load average，使其持续超过CPU物理核数。
- **OB-017** → **OB-016**: 高load average意味着大量进程在等待运行队列中。当I/O操作完成，进程被唤醒后，会立即争抢CPU资源执行后续计算，导致CPU在短时间内被大量活跃进程（包括数据库后端进程和OS内核处理I/O中断的进程）高度利用，使用率持续超过90%。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: DBA检查了慢查询的执行计划，发现虽然走了全表扫描，但查询条件涉及的列上已存在索引。通过`EXPLAIN ANALYZE`强制使用索引（如`set enable_seqscan=off;`）后，查询性能并未显著提升，且I/O等待依然很高。进一步查询`dbe_perf.statement`和`pg_stat_user_indexes`，确认相关索引的`idx_scan`计数在近期有增长，说明优化器曾经使用过索引，排除了索引缺失这一假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点CPU使用率持续超过95%，系统load average达到32（机器为16核）。业务侧反馈多个关键查询响应缓慢，应用日志出现超时错误。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

DBA登录主节点，首先使用`top`和`iostat`确认CPU和磁盘I/O状态。发现`%wa`（I/O等待）高达60%，`await`超过200ms。通过`gsql`连接数据库，查询当前活跃会话。

**观察到的现象**: OB-018, OB-001, OB-028

**执行的命令**:

```sql
top -c -u gaussdb
```

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid();"
```

**关键发现**: 发现大量`active`状态的会话，其`wait_event_type`多为`IO`（DataFileRead）。执行计划显示多个会话正在对同一张大表（`orders`）进行全表扫描（Seq Scan）。

**考虑的假设**: B1-RC-01, B1-RC-03
**排除的假设**: B1-RC-01：检查`orders`表结构，发现查询条件列`customer_id`和`order_date`上均存在复合索引。通过`set enable_seqscan=off`强制使用索引后，查询时间仍很长，且`iostat`显示I/O压力未减。查询`pg_stat_user_indexes`确认索引近期有使用记录。

### 根因确认 [T+30m]

怀疑表膨胀导致优化器误判。检查表的死元组和膨胀情况，并核对autovacuum配置。

**确认根因**: B1-RC-03
**证据**: 执行命令：`gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 2) as dead_ratio FROM pg_stat_user_tables WHERE relname='orders';"`，结果显示`n_dead_tup`高达数千万，`dead_ratio`超过0.4（40%）。接着检查autovacuum设置：`gsql -d postgres -c "SHOW autovacuum; SHOW autovacuum_max_workers;"`，返回结果为`autovacuum = off`，`autovacuum_max_workers = 0`。确认autovacuum被完全禁用，导致`orders`表的死元组长期无法清理，引发严重表膨胀。

### 修复措施

紧急清理死元组并恢复autovacuum。

**修复操作**:

- 1. 在业务低峰期，对`orders`表执行手动VACUUM FULL：`gsql -d postgres -c "VACUUM FULL VERBOSE ANALYZE orders;"`。
- 2. 修改数据库参数文件`postgresql.conf`，设置`autovacuum = on`，`autovacuum_max_workers = 3`，并根据表规模调整`autovacuum_vacuum_scale_factor`等阈值。
- 3. 使用`gs_ctl reload`重新加载配置。
- 4. 建立监控项，定期检查`pg_stat_user_tables`中的`n_dead_tup`和`dead_ratio`。
