# 长事务持锁导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-02** → **OB-010**: 一个长时间运行且未提交的事务（例如，一个未提交的批量数据更新）持有了表上的 AccessExclusiveLock 或 RowExclusiveLock。后续对该表或其相关行的 DML 操作（如 UPDATE、DELETE）需要获取相同或冲突的锁，从而被阻塞，形成锁等待队列。
- **OB-010** → **OB-004**: 大量并发查询因等待该长事务持有的锁而被阻塞，无法继续执行。这些查询的响应时间从正常的毫秒级急剧上升至数秒甚至数分钟，导致应用端出现大量超时告警和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量数据库查询超时告警。应用日志显示，多个核心业务模块的数据库操作响应时间从平时的 <100ms 飙升至 >30s，部分请求因超时失败。用户开始投诉页面加载缓慢或操作无响应。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先连接到主库，检查数据库整体状态和活跃会话。

**观察到的现象**: OB-010, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query_start, query FROM dbe_perf.session_stat WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session_stat s ON l.pid = s.pid WHERE NOT granted ORDER BY query_start;"
```

**关键发现**: 1. 活跃会话数（state='active'）接近 max_connections 上限，大量会话状态为 'active' 但查询执行时间极长。2. 发现一个 PID 为 7890 的会话，其查询为一个大范围的 UPDATE 语句，已运行超过 2 小时且未提交。3. 锁视图显示，大量其他会话（PID 7891, 7892, ...）正在等待 relation 为 'orders' 表上的 RowExclusiveLock，而该锁正被 PID 7890 持有。

**考虑的假设**: B1-RC-01, B2-RC-01, A6-RC-02
**排除的假设**: B1-RC-01 (缺少必要索引): 检查了被阻塞查询的执行计划（通过 EXPLAIN），发现它们都使用了合适的索引，排除因全表扫描导致的性能退化。, B2-RC-02 (存储I/O排队): 检查操作系统 iostat 和数据库的 pg_stat_io 视图，未发现磁盘 I/O 等待率（await）持续高或 I/O 使用率饱和的情况。

### 根因确认 [T+15m]

进一步分析持锁会话的详细信息，确认根因。

**确认根因**: A6-RC-02
**证据**: 1. 查询持锁会话详情：`gsql -d postgres -c "SELECT pid, xact_start, query_start, state_change, state, query FROM dbe_perf.session_stat WHERE pid = 7890;"`。结果显示，该事务（xact_start）开始于 2 小时前，且当前查询（一个 UPDATE 语句）也已运行 2 小时，状态为 'active'，但未提交。2. 该会话持有了 'orders' 表上的 AccessExclusiveLock（来自未提交的 DDL？）或大量 RowExclusiveLock（来自未提交的批量UPDATE），阻塞了所有需要对同一行或同一表进行修改的并发操作。3. 应用团队确认，该会话对应一个后台数据修复脚本，脚本逻辑错误导致事务开启后未设置超时和提交点，持续运行。

### 修复措施

与业务方确认后，终止阻塞源头长事务，并优化相关脚本。

**修复操作**:

- 使用超级用户权限终止阻塞源进程：`SELECT pg_terminate_backend(7890);`。
- 监控锁等待视图，确认其他被阻塞的会话陆续恢复正常执行，响应时间下降。
- 与应用开发团队复盘，要求所有后台批处理脚本必须：a) 设置 statement_timeout 和 idle_in_transaction_session_timeout；b) 将大事务拆分为小批次并逐批提交；c) 避免在业务高峰时段执行大规模数据操作。
- 考虑在数据库层面全局设置更合理的 idle_in_transaction_session_timeout 参数。
