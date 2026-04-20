# 应用连接池配置不当导致主库CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-10** → **OB-018**: 应用层连接池配置不当，导致短时间内创建了大量数据库连接，每个连接都执行查询，使得 pg_stat_activity 视图中活跃会话数激增。
- **OB-018** → **OB-004**: 大量并发活跃查询同时竞争有限的 CPU、内存和 I/O 资源，导致每个查询获取资源的时间片减少，执行时间被拉长，整体查询响应时间显著升高。
- **OB-004** → **OB-016**: 查询执行时间变长意味着每个查询占用 CPU 的时间增加。在大量并发查询的背景下，CPU 需要不断进行上下文切换并处理查询逻辑，导致 CPU 使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 CPU 使用率持续超过 95%，且 load average 达到 48（机器为 32 核）。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA 登录主节点，首先使用 top 命令确认是 gaussdb 进程占用大量 CPU。随后通过 gsql 连接数据库，检查当前活跃会话和系统负载。

**观察到的现象**: OB-018, OB-004

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*) FROM dbe_perf.session WHERE state = 'active';"
```

```sql
gsql -p 5432 -d postgres -c "SELECT datname, usename, application_name, client_addr, state, query FROM dbe_perf.session WHERE state = 'active' LIMIT 10;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT pg_sleep(1);" -- 测试简单查询响应
```

**关键发现**: 1. top 显示 gaussdb 进程 CPU 占用率合计约 920%。2. 查询 dbe_perf.session 发现活跃会话数（state='active'）高达 380 个，远超平时水平（约50个）。3. 这些活跃会话大部分来自同一个应用 IP，执行着不同的业务查询。4. 执行简单查询 pg_sleep(1) 响应时间超过 3 秒，明显变慢。

**考虑的假设**: C1-RC-01, C1-RC-02, B1-RC-10
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查 pg_stat_statements 或部分活跃查询的执行计划，未发现异常的全表扫描激增。, C1-RC-02 (高并发短查询CPU争抢)：现象符合，但需要进一步确认源头是查询本身还是承载查询的连接数激增。

### 根因确认 [T+20m]

DBA 联系应用团队，确认在告警时间点附近进行了应用发布。检查应用新版本的连接池配置，并与数据库当前连接数进行比对分析。

**确认根因**: B1-RC-10
**证据**: 1. 应用配置显示，新版本将数据库连接池的最大连接数错误地从 100 修改为 1000。2. 数据库端查询 `SELECT count(*) FROM pg_stat_activity WHERE application_name = '问题应用名';` 结果接近 400，且持续高位。3. 在应用回滚连接池配置后，数据库活跃连接数逐渐下降至正常水平，同时 CPU 使用率也随之回落。这证实了过高的并发连接数是导致资源争抢和 CPU 饱和的根源。

### 修复措施

修复应用连接池配置，并优化数据库连接管理。

**修复操作**:

- 紧急回滚应用版本的连接池配置，将最大连接数恢复至合理的 100。
- 在数据库层面，建议应用方使用连接池的闲置超时和最大生命周期配置，避免连接无限增长。
- 监控数据库 `dbe_perf.session` 视图，对异常连接数增长设置告警。
