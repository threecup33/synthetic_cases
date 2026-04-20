# 因 statement_timeout 设置过小导致应用查询频繁超时与重试

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `statement_timeout` = `5s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-05** → **OB-005**: 数据库会话级别的 `statement_timeout` 参数被设置为一个较小的值（如 5 秒）。当复杂查询或数据量大的查询执行时间超过此阈值时，数据库内核会主动中断该语句的执行，但在 `pg_stat_activity` 视图中，该会话状态可能仍显示为 `active` 或 `idle in transaction`，表现为语句长时间运行却无实际进展。
- **OB-005** → **OB-004**: 应用端（如 JDBC/ODBC 驱动）在收到数据库因 `statement_timeout` 而发送的查询中断信号（如 `FATAL` 或错误消息）后，通常会进行重试。多次重试失败或连接重置的累积时间，加上网络往返延迟，导致从应用视角观察到的整体查询响应时间（从发起请求到收到明确成功/失败结果）异常升高，远超单次 `statement_timeout` 的设定值。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用团队告警，称核心业务报表查询接口响应时间从平时的 2-3 秒飙升至 30 秒以上，大量请求超时，用户投诉激增。监控系统显示数据库主节点负载（CPU、IO）并无显著异常。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先登录主库，使用 gsql 连接数据库，检查当前活跃会话和慢查询。发现大量来自报表应用的会话，其状态在 `active` 和 `idle in transaction` 之间快速切换，但查询文本显示的是相同的复杂报表 SQL。尝试在数据库端手动执行其中一个查询，执行很快（2秒内）并返回了 `statement timeout` 错误。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, application_name, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE application_name LIKE '%ReportApp%' AND state != 'idle' ORDER BY duration DESC;"
```

```sql
gsql -d postgres -p 5432 -c "SHOW statement_timeout;"
```

```sql
gsql -d postgres -p 5432 -c "SET statement_timeout='5s'; SELECT /* 报表查询 */ COUNT(*), SUM(amount) FROM large_transaction_table WHERE create_date > '2023-01-01' GROUP BY region_id;"
```

**关键发现**: 1. `pg_stat_activity` 中观察到大量报表查询会话，但单个 `duration` 很少超过 10 秒，与应用的 30 秒超时感知不符。2. `SHOW statement_timeout` 显示值为 `5s`。3. 手动执行报表查询，约 5 秒后返回错误：`FATAL:  statement timeout`. 查询并未真正运行很久就被中断。

**考虑的假设**: B1-RC-01, B1-RC-02, C4-RC-01
**排除的假设**: B1-RC-01 (缺少索引)：查询执行计划显示已使用索引，且手动执行时计划成本正常。, B1-RC-02 (统计信息滞后)：`pg_stat_all_tables` 显示相关表最近有 analyze 记录。, C4-RC-01 (磁盘IO高)：`iostat` 和 `dbe_perf.session_stat` 显示磁盘读写延迟正常，无排队。

### 根因确认 [T+20m]

结合手动执行立即报超时错误的现象，DBA 怀疑是资源限制导致。进一步与应用开发人员确认，得知应用端设置了 30 秒的业务超时，并在捕获到数据库连接异常或查询错误时会立即进行重试（最多3次）。DBA 检查了数据库日志（pg_log），发现大量包含 `statement timeout` 的 FATAL 错误日志，时间戳与应用告警时间吻合。确认根因是数据库层 `statement_timeout=5s` 的设置对于该复杂报表查询过于严格，查询在5秒内无法完成即被中断，应用端重试机制导致总响应时间叠加至 5s * (1+重试次数) + 网络开销，最终表现为 OB-004。

**确认根因**: D3-RC-05
**证据**: 1. `SHOW statement_timeout` 确认参数值为 5s。2. 手动执行目标 SQL 复现了 `statement timeout` 错误。3. 数据库日志（`grep 'statement timeout' pg_log/postgresql-*.log`）在告警时段内有密集相关错误记录。4. 与应用侧确认的重试逻辑匹配。

### 修复措施

与业务方评估后，根据该报表查询的实际数据量和复杂度，将 `statement_timeout` 参数调整至一个合理的值（如 60s），并为该特定会话或用户通过 `SET` 命令设置更长的超时。同时建议应用侧优化查询或考虑异步处理机制。

**修复操作**:

- 使用 gsql 执行：`ALTER DATABASE postgres SET statement_timeout TO '60s';`
- 通知应用团队重启连接池或特定会话以生效新参数。
- 在数据库监控中增加对 `statement timeout` 错误日志的告警。
