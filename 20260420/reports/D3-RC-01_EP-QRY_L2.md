# 应用账号权限缺失导致查询锁等待超时与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `statement_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-01** → **OB-005**: 应用账号 `app_user` 对 `report_data` 表缺少 `SELECT` 权限，导致其发起的查询无法获取数据，但该查询在等待获取锁（如 AccessShareLock）以检查权限或执行计划时，会进入等待状态，表现为长时间运行但无实际进展。
- **OB-005** → **OB-012**: 由于权限检查或后续操作需要获取表级锁，而该锁可能被其他持有 `AccessExclusiveLock` 的 DDL 操作（如 `ALTER TABLE`）长时间占用。`app_user` 的查询因权限问题在等待锁时，其等待时间超过了数据库配置的 `lock_timeout`（例如默认的 1 分钟），从而触发超时错误。
- **OB-012** → **OB-004**: 应用端在收到 `lock_timeout` 错误后，通常会进行重试。大量并发查询因权限问题反复触发锁等待超时和重试，导致整体查询成功率下降，平均响应时间（包含重试等待时间）显著升高，最终引发应用超时告警和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用监控告警，显示核心报表查询接口平均响应时间从正常的 200ms 飙升至 15 秒以上，大量请求超时失败。登录数据库主节点，通过 `gsql` 连接后查询 `dbe_perf.statement` 视图，发现涉及 `report_data` 表的查询平均执行时间异常升高，且失败率激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先排查是否存在资源瓶颈或慢查询。
1. 检查 `pg_stat_activity`，发现大量来自 `app_user` 的查询状态为 `active`，但已运行数十秒，远超其历史正常执行时间。
2. 使用 `SELECT pid, query, wait_event_type, wait_event, state FROM pg_stat_activity WHERE application_name LIKE '%app%' AND state = 'active';` 查看，发现这些查询的 `wait_event_type` 为 `Lock`，`wait_event` 为 `relation`，表明在等待关系锁。
3. 进一步查询锁信息：`SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.application_name LIKE '%app%' AND NOT l.granted;`。发现 `app_user` 的查询在等待 `report_data` 表上的 `AccessShareLock`，而该锁被另一个 `pid` 持有的 `AccessExclusiveLock` 阻塞。
4. 检查持有排他锁的会话：`SELECT query, state, xact_start FROM pg_stat_activity WHERE pid = <blocking_pid>;`，发现是一个运维会话正在执行 `ALTER TABLE report_data ADD COLUMN new_col INT DEFAULT 0;`，该 DDL 已执行了较长时间。
5. 初步怀疑是 DDL 长事务阻塞了应用查询（B3-RC-02）。但观察到即使 `kill` 掉该 DDL 会话后，`app_user` 的新查询依然很快进入锁等待状态，且等待对象仍是 `report_data` 表。这不符合单纯 DDL 阻塞的特征。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT schemaname, query, calls, total_time, rows, (total_time/calls) as avg_time, queryid FROM dbe_perf.statement WHERE query LIKE '%report_data%' ORDER BY total_time DESC LIMIT 10;"
```

```sql
SELECT pid, query, wait_event_type, wait_event, state FROM pg_stat_activity WHERE application_name LIKE '%app%' AND state = 'active';
```

```sql
SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.application_name LIKE '%app%' AND NOT l.granted;
```

```sql
SELECT query, state, xact_start FROM pg_stat_activity WHERE pid = <blocking_pid>;
```

**关键发现**: 大量 `app_user` 查询在等待 `report_data` 表的 `AccessShareLock`。最初有一个 DDL 持有 `AccessExclusiveLock` 形成阻塞，但 DDL 被终止后，新的 `app_user` 查询仍会迅速进入锁等待状态。

**考虑的假设**: B3-RC-02
**排除的假设**: B3-RC-02 — DDL操作与DML争AccessExclusiveLock。因为阻塞源DDL被清除后，问题现象（新查询立刻进入锁等待）依旧持续，说明存在更深层次的、持续性的锁争用原因。

### 根因确认 [T+25m]

鉴于 `app_user` 查询持续等待 `AccessShareLock`，怀疑其权限可能有问题，导致在获取锁进行权限检查或执行时遇到障碍。
1. 切换到 `app_user` 角色测试权限：`SET SESSION AUTHORIZATION app_user;` 然后执行 `SELECT count(*) FROM report_data LIMIT 1;`。命令执行后长时间挂起，无结果返回。
2. 在另一个会话中，以管理员身份检查 `app_user` 对 `report_data` 表的权限：`\z report_data`。发现输出中 `app_user` 一行对应的权限为空。
3. 进一步确认：`SELECT grantee, privilege_type FROM information_schema.role_table_grants WHERE table_name = 'report_data' AND grantee = 'app_user';` 返回空结果。
4. 询问开发团队得知，最近一次上线后，该表被重建过，但重建脚本漏掉了为 `app_user` 重新授权 `SELECT` 的步骤。因此，`app_user` 自表重建后便失去了对该表的查询权限。

**确认根因**: D3-RC-01
**证据**: 1. 以 `app_user` 身份执行简单查询会挂起。2. 权限查询 (`\z` 和 `information_schema.role_table_grants`) 明确显示 `app_user` 对 `report_data` 表没有任何权限。3. 与上线变更记录吻合，确认了权限丢失的时间点。

### 修复措施

为应用账号补授权限，并优化权限管理流程。

**修复操作**:

- 以数据库管理员身份执行授权命令：`GRANT SELECT ON TABLE report_data TO app_user;`
- 验证授权后，应用查询立即恢复正常执行，锁等待消失，响应时间回落至正常水平。
- 将权限检查步骤加入数据库对象变更（尤其是重建表）的标准运维流程中，确保权限不丢失。
