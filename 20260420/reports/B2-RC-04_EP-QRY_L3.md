# 存储过程死循环导致线程池耗尽与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_thread_pool_size` = `500`
  - `thread_pool_attr` = `'16,2, (cpubindinfo:0-15)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 存储过程内部的死循环逻辑导致该会话的SQL执行无法完成，一直处于运行状态。
- **OB-005** → **OB-015**: 多个会话并发调用该有问题的存储过程，导致大量会话线程被死循环长期占用，无法释放，最终达到max_thread_pool_size上限。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的连接请求无法立即获得线程资源，只能在队列中等待，形成积压。
- **OB-014** → **OB-018**: 线程池队列积压导致大量会话连接在等待，这些会话在pg_stat_activity中显示为active状态，等待线程分配。
- **OB-018** → **OB-004**: 大量会话在队列中等待线程资源，导致新的业务查询请求无法被及时处理，整体查询响应时间显著升高，用户感知到应用超时。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005
- 排除证据: 通过gsql连接数据库，查询dbe_perf.wait_events视图，发现阻塞的会话并未等待任何锁事件（如‘Lock’、‘LWLock’）。进一步查询pg_locks视图，也未发现长时间持有且被其他会话等待的排他锁。排除了锁等待的可能性。

## 诊断过程

### 告警触发 [T+0m]

应用监控平台触发大量超时告警，多个业务模块反馈查询响应时间从毫秒级飙升至数十秒甚至超时。DBA收到用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查数据库整体状态。发现大量活跃查询，且部分查询运行时间异常长。初步怀疑是锁竞争或资源瓶颈。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT now() - query_start as runtime, query, pid FROM dbe_perf.session_stat WHERE state='active' ORDER BY runtime DESC LIMIT 10;"
```

**关键发现**: 发现超过300个会话状态为‘active’，其中数十个会话运行时间超过10分钟，执行的SQL均为‘CALL proc_calculate_batch(...)’。

**考虑的假设**: B2-RC-01
**排除的假设**: B2-RC-01。检查锁等待情况，未发现相关证据。

### 根因确认 [T+20m]

排除锁等待后，检查线程池状态和存储过程逻辑。发现线程池已满，队列积压。分析问题存储过程的源代码，发现其中存在一个基于游标的循环，在特定边界条件下退出条件判断错误，导致无限循环。

**确认根因**: B2-RC-04
**证据**: 1. 执行 `gsql -d postgres -c "SELECT sum(used_count) FROM dbe_perf.threadpool_status;"` 返回500，达到配置上限。`thread_pool_status`视图显示队列长度持续增长。
2. 联系开发人员获取存储过程`proc_calculate_batch`的源码，经代码审查，发现其中一段PL/pgSQL代码为：`WHILE v_counter <= 0 LOOP ... END LOOP;`，而`v_counter`的初始值由输入参数决定，当传入参数值<=0时，循环条件恒为真，导致死循环。
3. 应用日志证实，在故障发生前，恰好有一批参数异常的调度任务触发。

### 修复措施

立即终止问题会话，修复存储过程逻辑，并优化线程池监控。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE query LIKE '%proc_calculate_batch%' AND state='active';` 终止所有执行该问题存储过程的会话。
- 联系开发人员修复存储过程`proc_calculate_batch`中的循环边界判断逻辑，并重新部署。
- 在数据库中增加对关键存储过程的执行超时控制，例如使用`statement_timeout`参数。
- 增强对`dbe_perf.threadpool_status`的监控告警。
