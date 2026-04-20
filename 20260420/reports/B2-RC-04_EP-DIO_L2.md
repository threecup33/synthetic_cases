# 存储过程死循环引发磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 存储过程内部的死循环逻辑导致该会话的SQL语句执行无法结束，在pg_stat_activity中持续显示为‘active’状态。
- **OB-005** → **OB-004**: 大量会话因执行死循环函数而长时间运行，阻塞了数据库连接池和计算资源，导致其他正常业务查询的响应时间显著升高。
- **OB-004** → **OB-028**: 系统负载升高，大量查询（包括正常查询和死循环会话）并发访问磁盘，导致I/O队列深度增加，磁盘await时间持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。主机房数据库服务器的数据盘（/gaussdb/data）平均await时间持续超过200ms，远超正常基线（<20ms）。同时，业务侧反馈多个应用模块查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主库，首先检查系统资源。使用iostat确认磁盘await高，%util接近100%。检查数据库活动会话，发现大量活跃查询。初步怀疑是慢查询或锁等待导致。

**观察到的现象**: OB-005, OB-004, OB-018

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: iostat显示磁盘await持续在250ms左右。pg_stat_activity显示有超过50个会话处于‘active’状态超过10分钟，且执行的查询语句高度相似，都调用了同一个存储过程 `proc_calculate_bonus()`。这些会话的持续时间远超业务预期。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01: 检查pg_locks和pg_stat_activity的wait_event字段，未发现明显的锁等待链。, B2-RC-02: 虽然磁盘I/O高，但这是结果而非原因。检查后台进程（如autovacuum, checkpoint），其活动频率正常，并非I/O争抢的源头。

### 根因确认 [T+25m]

聚焦于长时间运行的存储过程。通过gsql连接到问题会话，尝试分析其执行逻辑。由于会话被卡住，无法直接获取当前执行计划。转而检查该存储过程的定义，并模拟调用参数进行测试。

**执行的命令**:

```sql
gsql -d postgres -c "\sf proc_calculate_bonus"
```

```sql
gsql -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%proc_calculate_bonus%' AND state='active' AND now()-query_start > interval '10 minutes' LIMIT 1;"
```

**确认根因**: B2-RC-04
**证据**: 查看存储过程 `proc_calculate_bonus` 的定义，发现其中包含一个基于游标的循环更新逻辑。代码审查发现，循环的退出条件 `WHILE v_cur%FOUND` 在特定数据场景下（当游标结果集为空时，`v_cur%FOUND` 初始为NULL）可能被错误评估，导致WHILE循环条件恒为真，进入死循环。终止其中一个问题会话后，磁盘I/O压力略有缓解，但新的相同调用仍在产生。这证实了是应用逻辑缺陷（死循环）导致了会话堆积和资源耗尽。

### 修复措施

1. 紧急层面：批量终止所有执行该问题存储过程的会话，恢复系统I/O能力。2. 根本解决：联系开发团队修复存储过程 `proc_calculate_bonus` 中的循环退出条件逻辑，并进行严格的测试。3. 预防措施：在数据库中设置 `statement_timeout` 或通过资源管理对特定业务SQL进行执行时间限制，避免单个语句耗尽资源。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%proc_calculate_bonus%' AND state='active';` 清理所有卡住会话。
- 协助开发修复存储过程代码，将循环条件改为 `WHILE v_cur%FOUND LOOP` 并在循环内显式执行 `FETCH v_cur INTO ...;`。
- 在数据库参数中临时设置 `statement_timeout = '5min'` 以防止类似情况长时间运行。
