# CN节点statement_timeout参数误设致查询锁等待堆积与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-04** → **OB-005**: CN节点上`statement_timeout`参数被误设为0（无限等待），导致任何被阻塞的查询都不会因超时而终止，持续显示为running状态。
- **OB-005** → **OB-010**: 大量长时间running的查询（如被锁阻塞的DML）持续持有其已获得的锁（如行锁），并等待其他锁资源。这些会话在`pg_stat_activity`中表现为活跃状态，阻塞了后续需要相同锁资源的查询，形成锁等待链。
- **OB-010** → **OB-004**: 锁等待导致后续依赖相同数据对象的查询（无论是被直接阻塞还是等待锁队列）无法执行，应用端感知到的查询响应时间（从发送到收到结果）显著增加，甚至超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务服务的数据库查询平均响应时间（P99）从正常的几十毫秒飙升至数秒，部分接口开始超时。DBA通过gsql连接CN节点，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查CN节点资源使用情况，CPU、内存、磁盘I/O均正常，排除硬件资源瓶颈。接着查询`dbe_perf.session_stat_activity`视图，发现大量查询状态为‘active’，但执行时间（query_start）已过去数分钟甚至更久，且这些查询多涉及同一张核心业务表。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_stat_activity WHERE state='active' AND query NOT LIKE '%session_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/stat | awk '{print $4}'`
```

**关键发现**: 发现超过20个会话执行时间超过300秒，状态仍为active，查询语句均为对表`t_order`的UPDATE或SELECT FOR UPDATE操作。系统负载不高。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）和B3-RC-01（长事务未及时提交持锁）是现象，但需要找到为什么这些阻塞查询不超时终止的根本原因。

### 根因确认 [T+15m]

DBA怀疑是锁等待导致。查询锁等待信息，确认存在锁等待链。但通常GaussDB会配置`statement_timeout`（例如5分钟）来自动终止长时间运行的语句。检查当前CN节点的参数配置，发现`statement_timeout`被设置为0。

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pg_blocking_pids(pid) as blocking_pids, pid, query FROM dbe_perf.session_stat_activity WHERE state='active' AND wait_event_type='Lock';"
```

```sql
gsql -d postgres -p 25308 -c "SHOW statement_timeout;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT name, setting, source FROM pg_settings WHERE name='statement_timeout';"
```

**确认根因**: A4-RC-04
**证据**: `statement_timeout`参数显示为`0`，且`source`字段为`configuration file`，表明是在CN的`postgresql.conf`配置文件中被错误地设置为0（无限等待）。这使得任何被锁阻塞的DML语句永远不会因超时而被服务器取消，持续占用连接和持有/等待锁资源，导致锁等待链不断增长，最终表现为所有关联查询的响应时间异常升高。

### 修复措施

立即动态修改参数以快速恢复，并永久修正配置文件。

**修复操作**:

- 使用gsql在CN节点执行：`ALTER SYSTEM SET statement_timeout TO '5min';`
- 执行`SELECT pg_reload_conf();`使动态参数生效。
- 终止部分最老的阻塞会话以快速打破锁等待链：`SELECT pg_terminate_backend(pid) FROM (SELECT pid FROM dbe_perf.session_stat_activity WHERE state='active' AND now()-query_start > '10 min' ORDER BY query_start LIMIT 5) t;`
- 检查应用日志，确认响应时间恢复正常。
- 永久修复：编辑CN节点的`/gaussdb/data/data_cn/postgresql.conf`文件，将`statement_timeout`设置为合理的值（如`300s`），并确保其他CN节点配置一致。
