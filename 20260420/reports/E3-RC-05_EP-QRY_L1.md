# 权限不足的DDL操作阻塞业务查询导致响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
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
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-05** → **OB-005**: 运维人员使用权限不足的账号执行在线表结构变更（ALTER TABLE ADD COLUMN），该操作需要获取表的AccessExclusiveLock。由于账号缺少必要的SUPERUSER权限或对象所有者权限，该DDL语句在等待锁时无法获取到足够的系统资源（如锁队列优先级），导致语句长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-004**: 该DDL语句持有的AccessExclusiveLock阻塞了后续所有对该表的DML操作（SELECT, INSERT, UPDATE, DELETE）。应用发起的业务查询在等待该锁时被挂起，导致大量查询的响应时间从毫秒级飙升至分钟级，整体表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警和应用团队投诉，核心业务系统的多个关键查询响应时间从平均50ms突增至超过30秒，大量请求超时。通过gsql连接数据库，在dbe_perf.session_history中观察到大量活跃查询状态为‘active’，但执行时间远超平时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先排查是否存在资源瓶颈或慢查询。使用gsql检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session_statistics s ON l.pid = s.pid WHERE NOT granted ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, count(*) FROM dbe_perf.locks WHERE granted GROUP BY relation, mode ORDER BY count DESC LIMIT 5;"
```

**关键发现**: 发现一个ALTER TABLE orders ADD COLUMN new_flag int;语句已运行超过5分钟，状态为‘active’。该语句持有对‘orders’表的AccessExclusiveLock（已grant）。同时，有数百个会话在等待对‘orders’表的AccessShareLock或RowExclusiveLock，这些会话的查询都已运行数十秒且无进展。系统CPU、内存、磁盘I/O使用率均正常。

**考虑的假设**: B2-RC-01, B3-RC-02
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：检查orders表未发现长时间未提交的DML事务。B3-RC-02（DDL与DML争锁）：现象符合，但需要进一步确认为何此DDL执行如此之久，而非简单的锁竞争。

### 根因确认 [T+15m]

深入分析执行DDL的会话。发现该会话由运维人员发起，但使用的账号并非表所有者或超级用户。尝试理解权限不足如何导致锁长时间持有。

**确认根因**: E3-RC-05
**证据**: 执行命令：gsql -d postgres -c "SELECT usename, usesuper, usecreatedb FROM pg_user WHERE usename = (SELECT usename FROM dbe_perf.session_statistics WHERE pid = <DDL_PID>);" 结果显示，执行DDL的账号‘ops_user’的usesuper字段为‘f’（非超级用户）。进一步检查该用户是否为表‘orders’的所有者：gsql -d postgres -c "SELECT relowner::regrole FROM pg_class WHERE relname='orders';"，所有者是‘app_owner’，与‘ops_user’不同。在GaussDB/openGauss中，非超级用户且非对象所有者执行某些DDL（如ADD COLUMN）时，内部需要获取额外的系统锁或进行额外的权限检查，在某些版本或负载下，如果权限链复杂或系统繁忙，可能导致该操作在获取最终AccessExclusiveLock后，内部准备阶段异常缓慢，表现为长时间‘running’，实际上是在等待某种内部授权或资源，但外部表现为持锁阻塞。同时，检查日志(pg_log)发现该时间段有关于权限检查的警告信息。

### 修复措施

终止阻塞的DDL操作，使用具备足够权限的账号重新执行变更，并规范运维流程。

**修复操作**:

- 使用超级用户账号登录，执行：SELECT pg_terminate_backend(<DDL_PID>); 终止阻塞的DDL会话。
- 立即观察到等待‘orders’表锁的会话陆续恢复正常，查询响应时间回落。
- 通知运维人员，使用表所有者‘app_owner’账号或具有相应权限的账号重新执行ALTER TABLE操作。
- 制定规范：在线DDL操作必须由对象所有者或超级用户执行，并在业务低峰期进行。
