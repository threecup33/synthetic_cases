# 应用账号权限缺失导致查询挂起与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-01** → **OB-005**: 应用连接使用的数据库账号对目标表缺少 SELECT 权限，导致其发起的查询在获取表元数据后，进入等待权限检查通过的状态，表现为语句长时间处于‘running’但无实际进展。
- **OB-005** → **OB-004**: 大量查询因权限问题在数据库内部挂起，无法完成执行并返回结果。应用端等待超时，从用户视角观察到查询响应时间异常升高，最终触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示核心业务应用的数据库查询平均响应时间（P99）从平时的50ms飙升至30秒，大量请求超时。应用日志中频繁出现‘数据库操作超时’错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库负载和活动会话。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query, now() - xact_start AS duration FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'ClientRead' OR wait_event LIKE '%Lock%';"
```

**关键发现**: 发现大量来自同一应用（application_name='core-app'）的会话，状态为‘active’，执行的SQL是简单的SELECT语句（如 SELECT * FROM order_table WHERE order_id = $1），但持续时间（duration）已超过20秒。等待事件视图未显示明显的锁等待或I/O等待。

**考虑的假设**: B2-RC-01, B1-RC-01
**排除的假设**: B, 2, -, R, C, -, 0, 1, （, 等, 待, 行, 锁, ）, ：, 检, 查, p, g, _, l, o, c, k, s, 视, 图, ，, 未, 发, 现, 相, 关, 表, 上, 有, 排, 他, 锁, 。, B, 1, -, R, C, -, 0, 1, （, 缺, 少, 索, 引, 导, 致, 全, 表, 扫, 描, ）, ：, 该, 查, 询, 条, 件, 字, 段, o, r, d, e, r, _, i, d, 为, 主, 键, ，, 执, 行, 计, 划, 应, 为, 索, 引, 扫, 描, ，, 且, 问, 题, 表, 现, 为, 语, 句, 挂, 起, 而, 非, C, P, U, /, I, O, 消, 耗, 高, ，, 故, 排, 除, 。

### 根因确认 [T+15m]

进一步分析挂起会话的内部状态。通过查询系统进程详情，并模拟应用连接进行权限测试。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, waiting, wait_event_type, wait_event FROM pg_stat_activity WHERE application_name = 'core-app' AND state = 'active' LIMIT 1;"
```

```sql
gsql -U app_user -d business_db -c "EXPLAIN SELECT * FROM order_table WHERE order_id = 'test';"
```

```sql
gsql -U sysadmin -d business_db -c "\dp order_table"
```

```sql
gsql -U sysadmin -d business_db -c "SELECT grantee, privilege_type FROM information_schema.role_table_grants WHERE table_name = 'order_table';"
```

**确认根因**: D3-RC-01
**证据**: 1. 挂起的会话wait_event_type为‘Client’， wait_event为‘ClientRead’，表明数据库进程在等待客户端（但此时是内部权限检查流程）。2. 使用应用账号‘app_user’执行EXPLAIN时，命令同样挂起。3. 使用管理员账号检查order_table的权限，发现最近一次表结构变更（ALTER TABLE）后，权限被重置，账号‘app_user’对该表的SELECT权限被意外撤销。因此，应用发起的任何对order_table的查询都在权限检查阶段被阻塞，导致语句挂起（OB-005），进而引发应用端超时（OB-004）。

### 修复措施

立即修复权限配置，并观察应用恢复情况。

**修复操作**:

- 使用管理员账号连接业务数据库：gsql -U sysadmin -d business_db
- 执行授权命令：GRANT SELECT ON order_table TO app_user;
- 通知应用团队重启连接池或重试失败请求。
- 审查近期变更流程，增加权限检查步骤，防止类似问题复发。
