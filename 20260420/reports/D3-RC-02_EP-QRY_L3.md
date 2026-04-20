# 因函数被删除引发的连锁锁等待与查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `30s`
  - `max_connections` = `1000`
  - `enable_thread_pool` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-02** → **OB-005**: 一个依赖函数`calculate_bonus`的复杂报表查询，在函数被意外删除后，执行计划生成阶段因找不到函数定义而卡住，导致查询长时间处于`running`状态但无实际进展。
- **OB-005** → **OB-010**: 该卡住的查询持有了其所依赖的表的`AccessShareLock`，后续其他需要对该表进行DDL操作（如添加索引）的会话因等待该锁而被阻塞，形成锁等待链。
- **OB-010** → **OB-012**: 锁等待链中的会话（如执行DDL的会话）等待时间超过了数据库配置的`lock_timeout`（例如30秒），导致这些会话被强制中断并报错，但源头查询仍在运行。
- **OB-012** → **OB-018**: 由于源头查询未结束，锁等待链不断形成和超时中断，应用端因超时错误而重试，导致`pg_stat_activity`中积累了大量的`active`状态查询（包括源头查询和重试的新查询）。
- **OB-018** → **OB-004**: 大量`active`查询（尤其是重试的查询）竞争数据库连接和CPU资源，同时锁争抢加剧，导致整个数据库的查询响应时间普遍升高，应用端出现大面积超时。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA使用`gsql`连接到数据库，执行`\du`和`\dp report_data`命令检查用户权限和表权限，确认执行报表查询的应用账号`app_user`对`report_data`表及`schema`拥有`SELECT`和`EXECUTE`权限。同时，检查`pg_hba.conf`确认连接配置无误。权限检查结果排除了权限问题。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心报表系统的平均查询响应时间（P99）从正常的200ms飙升至15秒以上，应用日志中出现大量数据库查询超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005, OB-010, OB-012, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query, now() - xact_start AS duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, now() - query_start AS wait_duration FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY wait_duration DESC;"
```

```sql
gsql -d postgres -p 5432 -c "\du app_user"
```

```sql
gsql -d postgres -p 5432 -c "\dp report_data"
```

**关键发现**: 1. 发现一个pid为`1001`的会话，其查询`SELECT * FROM generate_report(...)`已运行超过1小时，状态为`active`，但无任何CPU和I/O消耗（OB-005）。2. 多个其他会话（pid 1002, 1003...）在等待`relation`锁，被阻塞的语句是`CREATE INDEX ON report_data(...)`，等待时间已超过20秒（OB-010, OB-012）。3. `pg_stat_activity`中`active`状态的查询数量高达80+，远超平时（OB-018）。4. 权限检查显示`app_user`账号拥有正常权限。

**考虑的假设**: D3-RC-01, B2-RC-01, D3-RC-02
**排除的假设**: D3-RC-01: 通过权限检查命令排除了权限配置错误。, B2-RC-01: 检查了被锁表`report_data`上的行锁（`SELECT * FROM pgrowlocks('report_data')`），未发现任何行级锁，排除行锁阻塞。

### 根因确认 [T+25m]

聚焦于长时间运行的源头查询`pid=1001`。尝试分析其查询计划，并检查其依赖的对象。

**确认根因**: D3-RC-02
**证据**: 执行命令`gsql -d postgres -p 5432 -c "EXPLAIN (VERBOSE) SELECT * FROM generate_report('2024-01');"`。输出报错：`ERROR: function generate_report(unknown) does not exist`。进一步检查函数定义：`gsql -d postgres -p 5432 -c "\df generate_report"`，返回结果为空。与开发团队确认，该函数在凌晨的部署脚本中被误删除。源头查询在解析和执行计划生成阶段，因无法找到函数`generate_report`而陷入异常等待状态，但未立即报错，反而持有了表锁，引发了后续的连锁阻塞。

### 修复措施

终止阻塞源头，恢复被删除的函数。

**修复操作**:

- 1. 在gsql中执行`SELECT pg_terminate_backend(1001);`终止长时间运行的源头会话，释放其持有的锁。
- 2. 观察锁等待链解除，`CREATE INDEX`等DDL操作自动继续执行。
- 3. 从备份或版本控制系统中获取函数`generate_report`的DDL语句，在gsql中重新创建该函数。
- 4. 通知应用团队重试报表查询，确认功能恢复正常。
- 5. 建议运维团队完善部署脚本的审核流程，增加关键对象删除前的检查。
