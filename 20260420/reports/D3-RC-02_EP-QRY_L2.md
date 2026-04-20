# 误删物化视图导致关键报表查询挂起及接口超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `statement_timeout` = `300s`
  - `lock_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-02** → **OB-010**: 一个后台运维脚本错误地删除了一个被频繁访问的物化视图（MATERIALIZED VIEW），而另一个正在执行的复杂报表查询（包含对该物化视图的引用）的事务尚未结束。当该报表查询执行到需要访问该物化视图的子计划时，会尝试获取该物化视图上的 AccessShareLock，但由于对象已被删除，锁管理器无法找到对应的锁对象，导致该会话进入一种特殊的等待状态（等待一个不存在的锁），在 pg_stat_activity 中表现为等待事件。
- **OB-010** → **OB-005**: 由于会话在等待一个因对象被删除而无法获取的锁，该查询的执行线程被挂起，无法继续执行后续的查询计划。在 pg_stat_activity 视图中，该查询的状态将长时间保持为 'active'，但没有任何 CPU 或 I/O 消耗的增长，查询进度停滞。
- **OB-005** → **OB-004**: 该报表查询是应用端一个关键业务接口的核心部分。查询线程被挂起后，应用端在等待数据库响应时最终触发 statement_timeout（例如配置为 5 分钟）而报错。从应用监控视角看，该接口的响应时间从平时的秒级飙升至超时时间（5分钟），导致大量用户请求超时，触发应用告警和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用监控告警，显示核心报表查询接口平均响应时间从 2 秒异常升高至 5 分钟，大量请求超时。同时，有业务用户投诉报表无法加载。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先登录主库，使用 gsql 连接数据库，查询当前活跃会话，寻找慢查询。发现一个关键的报表查询 SQL 已运行超过 300 秒，状态为 'active'，但 wait_event 列显示非空，表明它在等待某个事件。同时，该查询的 query_id 在 dbe_perf.statement_history 中近期执行时间均正常（~2秒）。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, now()-query_start as duration, state, wait_event, query FROM pg_stat_activity WHERE state='active' AND application_name='ReportApp' ORDER BY duration DESC LIMIT 5;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT query, avg_duration_time FROM dbe_perf.statement_history WHERE query like '%report_summary_mv%' ORDER BY start_time DESC LIMIT 10;"
```

**关键发现**: 找到一个 PID 为 25489 的会话，其查询已运行 310 秒，wait_event 显示为 'relation extension lock'（这是一个误导性的显示，实际是锁等待的一种表现）。查询语句中包含对物化视图 'report_summary_mv' 的引用。

**考虑的假设**: B2-RC-01, B3-RC-01, C4-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞): 检查了 pg_locks 和 pg_stat_activity，未发现与 25489 会话在相同表上行锁冲突的其他事务。, B3-RC-01 (长事务未及时提交持锁): 检查了长时间运行的事务，未发现持有 AccessExclusiveLock 的 DDL 操作。, C4-RC-01 (磁盘I/O时延高): 检查操作系统 iostat，磁盘 await 和 util 均在正常范围，且该查询已挂起，无活跃 I/O。

### 根因确认 [T+15m]

DBA 注意到查询中引用的物化视图 'report_summary_mv'。尝试直接查询该物化视图，发现报错“关系不存在”。检查 pg_class 系统表确认该物化视图已被删除。进一步查询审计日志（pg_audit）或操作历史，发现约在 310 分钟前，一个运维清理脚本错误地执行了 DROP MATERIALIZED VIEW report_summary_mv CASCADE; 命令。此时，挂起的查询正是在这个时间点之前开始执行的。当它执行到需要读取该物化视图时，因对象不存在而陷入等待。

**确认根因**: D3-RC-02
**证据**: 1. 执行 `gsql -c "\d report_summary_mv"` 返回错误 '关系 "report_summary_mv" 不存在'。2. 执行 `gsql -c "SELECT relname FROM pg_class WHERE relname = 'report_summary_mv';"` 返回空结果。3. 查询审计日志 `SELECT * FROM pg_audit WHERE object_name='report_summary_mv' AND statement_type='DROP' ORDER BY audit_time DESC LIMIT 1;` 确认了删除操作的时间和执行者。

### 修复措施

1. 立即终止被挂起的查询会话：`SELECT pg_terminate_backend(25489);`。2. 联系运维和开发团队，评估影响。由于物化视图是定期从基表刷新生成的，数据可以重建。3. 根据备份或基表数据，重新创建物化视图：`CREATE MATERIALIZED VIEW report_summary_mv AS ... ;`。4. 审查并修正错误的运维脚本，增加对关键对象的保护逻辑（如删除前检查是否有活跃查询依赖）。5. 建议为关键对象设置更严格的权限控制，避免误删除。

**修复操作**:

- 终止阻塞会话
- 从审计日志确认删除操作
- 重新创建物化视图
- 修复运维脚本
