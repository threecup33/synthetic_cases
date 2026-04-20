# 业务高峰期UPDATE导致死元组堆积，引发磁盘I/O等待飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期持续进行大批量UPDATE/DELETE操作，产生了大量死元组。由于autovacuum_vacuum_cost_limit和autovacuum_max_workers配置过低，导致autovacuum进程的清理速度远低于死元组的产生速度，使得表的死元组比例持续攀升。
- **OB-007** → **OB-028**: 表内积累了海量死元组，导致该表的物理文件（heap和索引）异常膨胀。后续对该表的任何查询（即使是点查）都需要扫描大量无效的物理页面，产生了远超正常水平的随机I/O，导致磁盘I/O等待队列变长，await指标持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点数据盘I/O等待时间（await）持续超过100ms，已持续15分钟，而业务侧反馈多个核心交易接口响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主节点，首先使用iostat确认I/O await指标确实很高，且%util接近100%。使用gsql连接数据库，检查当前活跃会话和慢SQL。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement_history WHERE start_time > now() - interval '30 minutes' ORDER BY duration desc LIMIT 10;"
```

**关键发现**: iostat显示磁盘await高达150ms。pg_stat_activity显示大量会话状态为‘active’，执行的SQL涉及几张核心业务表。statement_history显示这些SQL的执行时间比历史基线增长了5-10倍，执行计划显示大量Seq Scan和Index Scan，但扫描的行数（rows）远大于返回的行数。

**考虑的假设**: C4-RC-01, B1-RC-01
**排除的假设**: C4-RC-01 (随机读负载突增)：检查了同一存储上的其他业务，并未发现异常I/O模式，初步排除底层存储硬件或外部负载问题。, B1-RC-01 (缺少必要索引)：检查了慢SQL的执行计划，发现已经使用了索引扫描，但计划中的‘rows removed by index recheck’或实际扫描的索引块数异常高，暗示索引效率低下，可能不是单纯的缺索引问题。

### 根因确认 [T+25m]

怀疑是表膨胀导致索引扫描效率低下。进一步检查相关表的死元组和膨胀情况。

**确认根因**: B1-RC-06
**证据**: 运行以下命令检查核心业务表的膨胀情况：`gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 10000 ORDER BY dead_ratio DESC LIMIT 5;"` 发现一张核心交易流水表（txn_log）的n_dead_tup高达4500万，n_live_tup为5000万，dead_ratio接近0.47，远超autovacuum_vacuum_scale_factor=0.2的触发阈值。检查autovacuum进程：`gsql -d postgres -c "SELECT datname, pid, query, state FROM pg_stat_activity WHERE query LIKE '%autovacuum%' AND state = 'active';"` 发现只有一个autovacuum worker正在缓慢清理另一张小表。结合业务日志确认，在告警前2小时开始了一个持续性的后台对账任务，该任务对`txn_log`表进行了大量带条件的UPDATE操作，产生了巨量死元组。由于`autovacuum_max_workers=3`和`autovacuum_vacuum_cost_limit=200`的默认配置相对保守，无法快速清理如此大量的死元组，导致表急速膨胀。膨胀的表和索引使得所有相关查询的I/O开销激增，最终体现为磁盘await持续高位。

### 修复措施

临时增加autovacuum清理能力，并后续优化业务操作模式。

**修复操作**:

- 1. 在业务低峰期，临时调整该表所属数据库的autovacuum参数，加速清理：`gsql -d mydb -c "ALTER TABLE txn_log SET (autovacuum_vacuum_cost_limit = 2000);"` 并适当增加autovacuum workers。
- 2. 监控`pg_stat_progress_vacuum`视图，观察清理进度。
- 3. 建议业务方将大批量UPDATE任务拆分为小批次，并在每批次后提交事务，避免单事务产生过多死元组。
- 4. 长期方案：根据业务负载特征，重新评估并优化整个实例的autovacuum相关参数（autovacuum_max_workers, autovacuum_vacuum_cost_limit, autovacuum_vacuum_scale_factor）。
