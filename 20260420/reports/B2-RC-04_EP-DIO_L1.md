# 存储过程死循环引发磁盘I/O等待率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 一个被应用程序调用的存储过程内部存在逻辑错误，导致无限循环。该过程持续执行，永不返回，在数据库会话中表现为一个长期处于‘active’状态的查询。
- **OB-005** → **OB-028**: 该死循环过程内部包含对一个大表的循环更新操作。每次循环迭代都会产生少量WAL日志和脏页。由于进程长期持有事务不提交，autovacuum无法清理其产生的死元组，导致表持续膨胀。后续其他正常查询访问该表时，因有效数据分散，产生大量随机I/O，且checkpoint需要频繁刷写大量脏页，共同推高了磁盘I/O等待时间。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过100ms，而历史基线通常在5ms以下。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先登录数据库，使用系统视图检查当前活跃会话和I/O相关统计。

**观察到的现象**: OB-005, OB-007

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state='active');"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. 发现一个会话（pid=8848）的查询状态为‘active’，开始时间在2小时前，执行的是一条`CALL update_user_credit(...)`语句。
2. `session_stat`显示该会话的`tuples_fetched`和`tuples_returned`计数极高且仍在快速增长，但`blocks_read`增长缓慢，表明CPU计算密集。
3. `pg_stat_user_tables`显示`user_account`表的死元组数量异常高（超过5000万），且`last_autovacuum`时间远早于问题会话开始时间。
4. `iostat`确认磁盘`await`指标持续高位，`%util`接近100%。

**考虑的假设**: C4-RC-01, C4-RC-02, B2-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增): 检查`pg_stat_statements`未发现新的高频全表扫描查询。, C4-RC-02 (checkpoint I/O突发): 检查`pg_stat_bgwriter`，checkpoint写入频率和数量在正常范围，非周期性尖峰。, B2-RC-02 (存储子系统被挤占): 使用`pidstat -d`发现`gsql`进程(pid=8848)的I/O写入速率并不高，但CPU使用率接近100%，表明瓶颈在计算而非纯I/O排队。

### 根因确认 [T+25m]

聚焦于长时间运行的会话(pid=8848)。由于是存储过程调用，需要查看其内部逻辑。

**确认根因**: B2-RC-04
**证据**: 1. 联系开发人员获取`update_user_credit`存储过程的源代码。
2. 代码审查发现，过程中一个`WHILE`循环的退出条件依赖于一个被循环内语句更新的变量，但由于逻辑错误，该变量在某些分支下永远不会被更新，导致循环无法退出。
3. 在数据库中使用`pg_catalog.pg_proc`确认该过程存在且被频繁调用。
4. 通过`gsql`连接到该会话并尝试取消查询(`SELECT pg_cancel_backend(8848)`)后，磁盘`await`指标在几分钟内开始显著下降，验证了该会话是问题的源头。

### 修复措施

终止问题会话并修复存储过程逻辑。

**修复操作**:

- 执行 `SELECT pg_terminate_backend(8848);` 强制终止陷入死循环的会话。
- 与开发团队协作，修复存储过程 `update_user_credit` 中的循环退出逻辑。
- 在测试环境充分测试修复后的存储过程。
- 安排对 `user_account` 表执行 `VACUUM FULL` 或 `REINDEX` 以回收因死循环产生的大量死元组和膨胀空间（在业务低峰期进行）。
- 建议在存储过程中增加循环次数上限或超时控制，作为防御性编程措施。
