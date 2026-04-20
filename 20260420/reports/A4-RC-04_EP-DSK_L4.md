# CN节点错误配置引发表膨胀与连接风暴，共同导致磁盘爆满

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `10`
  - `autovacuum_naptime` = `3600s`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-04** → **OB-006**: CN节点上错误的配置参数 `autovacuum_naptime` 被设置为 3600s（1小时），导致自动统计信息收集和autovacuum的唤醒间隔过长，无法及时更新统计信息。
- **OB-006** → **OB-007**: 由于统计信息滞后，优化器无法准确评估死元组数量，导致autovacuum的触发条件（如`autovacuum_vacuum_scale_factor`）未被及时满足，死元组持续累积。
- **OB-007** → **OB-009**: 高死元组比例触发了autovacuum进程，但该进程在清理大表时需要获取AccessExclusiveLock，与业务高峰期的大量DML操作产生锁等待，导致autovacuum进程被阻塞。
- **OB-009** → **OB-027**: 被阻塞的autovacuum进程无法清理死元组，导致表文件持续膨胀（表膨胀），`pg_database_size()` 函数返回的数据库大小快速增长。
- **C3-RC-03** → **OB-027**: 表/索引的物理文件因死元组未被清理而持续膨胀，直接导致数据库占用的磁盘空间（`pg_database_size`）突增。
- **OB-027** → **OB-024**: 数据库文件（数据文件、WAL日志等）的持续增长最终耗尽了CN节点数据盘的空间，触发磁盘使用率告警。
- **A4-RC-04** → **OB-043**: CN节点上另一个错误配置 `max_connections` 被设置为一个极低的值（如10），当业务连接数超过此限制时，新的连接请求被拒绝，导致该CN节点无法正常服务，集群状态管理器（CM）将其标记为异常，集群进入降级运行状态（部分CN不可用）。
- **OB-043** → **OB-042**: 集群进入降级状态后，负载均衡器或客户端驱动将流量导向剩余的健康CN节点。当所有CN节点都因连接数满而拒绝连接时，从客户端视角看，所有连接尝试均被拒绝。
- **OB-042** → **OB-024**: 连接被拒绝导致应用端积压了大量重试请求和未提交的事务。当连接恢复的瞬间，这些积压的写操作（DML）爆发式执行，产生了远超平时的WAL日志和临时文件，加速了磁盘空间的消耗，与表膨胀因素共同导致磁盘快速写满。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过 `top` 和 `free -m` 命令观察，CN进程（gaussdb）内存占用稳定，未见持续增长或突然下降。系统日志 `/var/log/messages` 中未搜索到 `oom_killer` 关键字。`dbe_perf.session_memory` 视图显示会话内存使用正常，无异常泄漏进程。因此排除OOM崩溃。

### 假设 2: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 检查CN节点WAL目录 `pg_xlog`（或 `pg_wal`）使用率，虽然较高但并非主要空间占用者。使用 `du -sh $GAUSSDATA/pg_xlog` 和 `du -sh $GAUSSDATA/base` 对比，发现 `base` 目录（存储数据文件）的大小占用了超过80%的磁盘空间。CN日志中也未出现 `could not write to WAL` 或 `no space left on device` 的WAL写入错误。因此磁盘满是结果而非WAL写入失败的原因。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB集群中一个CN节点的数据盘使用率超过95%阈值。同时，业务侧反馈部分应用出现间歇性连接数据库失败。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录告警CN节点，首先检查磁盘空间构成，并查看集群状态和数据库日志。

**观察到的现象**: OB-027, OB-043, OB-042

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/gaussdb/data/base/* | sort -rh | head -10
```

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 1. `df -h` 确认 `/data` 分区使用率97%。2. `du` 命令显示 `base` 目录下几个核心业务表对应的OID目录异常巨大。3. `cm_ctl` 显示集群状态为 `Degraded`，该CN节点状态为 `Down`。4. 数据库日志中有大量 `FATAL: remaining connection slots are reserved for non-replication superuser connections` 错误。

**考虑的假设**: A4-RC-01, A4-RC-02
**排除的假设**: A4-RC-01 (通过内存和日志分析排除OOM), A4-RC-02 (通过空间构成分析排除WAL写满)

### 排查过程 [T+20m]

深入分析数据库内部状态。检查表膨胀情况和autovacuum状态，同时检查CN的配置参数。

**观察到的现象**: OB-007, OB-009, OB-006

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup),2) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, pid, state, query, wait_event_type, wait_event FROM dbe_perf.session WHERE query LIKE '%autovacuum%';"
```

```sql
gsql -p 25308 -d postgres -c "SHOW max_connections; SHOW autovacuum_naptime; SHOW autovacuum_vacuum_scale_factor;"
```

**关键发现**: 1. 多个核心业务表的 `dead_ratio` 超过30%，`n_dead_tup` 高达数百万。2. 发现一个autovacuum进程状态为 `active`，但 `wait_event` 显示 `Lock`。3. 关键参数显示：`max_connections=10`, `autovacuum_naptime=1h`, `autovacuum_vacuum_scale_factor=0.2`。参数设置极不合理。

**考虑的假设**: B1-RC-03, B3-RC-01

### 根因确认 [T+35m]

将现象串联，确认根因。极低的 `max_connections` 导致CN在业务高峰时拒绝连接，引发应用重试风暴。过长的 `autovacuum_naptime` 和较高的 `scale_factor` 导致统计信息更新和死元组清理严重滞后，死元组累积触发autovacuum后又与业务锁冲突，清理受阻，最终导致表文件持续膨胀。两个错误配置共同作用，加速了磁盘耗尽。

**确认根因**: A4-RC-04, C3-RC-03
**证据**: 1. 参数查询结果直接证实 `max_connections` 和 `autovacuum_naptime` 配置错误。2. 表统计信息显示高死元组比例，且autovacuum进程处于锁等待状态，验证了配置错误导致的连锁反应。3. 空间分析表明数据文件膨胀是磁盘满的主因，而非WAL或日志。

### 修复措施

1. 紧急清理磁盘空间：在业务低峰期，对膨胀最严重的表执行 `VACUUM FULL`（需评估锁影响）或通过 `gs_dump/gs_restore` 重建。2. 动态调整参数：通过 `gsql` 连接CN，执行 `ALTER SYSTEM SET max_connections TO 500;` 和 `ALTER SYSTEM SET autovacuum_naptime TO '1min';`（需根据负载调整）。3. 重载配置：执行 `SELECT pg_reload_conf();` 使部分参数生效。4. 重启CN节点使 `max_connections` 生效，并通过 `cm_ctl start -n <node_name>` 将其重新加入集群。5. 后续对集群所有节点的关键参数进行巡检和标准化。

**修复操作**:

- 执行VACUUM FULL on 关键表
- ALTER SYSTEM SET 修改错误参数
- pg_reload_conf()
- 重启CN节点并加入集群
- 参数标准化巡检
