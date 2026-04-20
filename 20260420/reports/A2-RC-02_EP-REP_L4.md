# 分布式集群因DN磁盘故障及长事务阻塞autovacuum导致复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_process_memory` = `32GB`
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_limit` = `200`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: DN所在节点的磁盘出现坏道，导致数据库进程在尝试读写特定数据文件时遭遇I/O错误，进程崩溃退出。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳检测机制发现该DN节点无响应，将其标记为下线状态。
- **OB-040** → **OB-043**: 集群检测到少数派DN（一个或多个，但未达到多数派）下线，为保证数据一致性，集群自动进入降级运行状态，停止向故障DN分发数据。
- **OB-043** → **OB-034**: 集群降级后，主DN需要等待所有存活的备DN完成WAL日志同步才能提交事务。由于集群整体处理能力下降和网络/磁盘负载重新分布，同步流程变慢，导致主备复制延迟持续升高。
- **B1-RC-06** → **OB-007**: 业务存在大量UPDATE/DELETE操作，产生了大量死元组，而autovacuum的清理速度（受`autovacuum_vacuum_cost_limit`等参数限制）跟不上死元组的产生速度。
- **OB-007** → **OB-009**: 表上死元组过多，触发了autovacuum进程进行清理。但该表上存在长时间运行的查询或事务持有AccessShareLock，导致autovacuum进程需要获取的ShareUpdateExclusiveLock被阻塞，进入锁等待。
- **OB-009** → **OB-010**: autovacuum进程等待锁的事件被记录在`pg_locks`和`pg_stat_activity`视图中，表现为锁等待。
- **OB-010** → **OB-034**: autovacuum进程被长事务阻塞，无法及时清理WAL日志中对应的旧版本元组信息，导致备库在应用这些WAL日志时需要处理更多的数据版本，回放速度变慢，加剧了主备复制延迟。

## 误导假设

### 假设 1: A2-RC-03 — 少数派DN网络中断

- 支持该假设的 OB: OB-034, OB-040
- 排除证据: 使用`cm_ctl query`查看集群状态，发现故障DN的`peer_state`为`Down`，但通过OS命令`ping`和`ssh`测试，该节点的网络连通性正常。进一步检查`/var/log/messages`和DN的`pg_log`，未发现网络超时或连接重置的错误，而是发现了磁盘I/O错误日志。

### 假设 2: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 检查故障DN崩溃前的监控记录（如`dbe_perf.session_memory`、`dbe_perf.session_stat`），未发现内存使用率有异常尖峰。同时，检查OS日志`/var/log/messages`，未发现OOM Killer相关的记录。故障DN的`postgresql.conf`中`max_process_memory`配置远小于物理内存总量，排除了配置超限。崩溃日志指向具体的文件读写错误，而非内存分配失败。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：集群主备复制延迟持续升高，且超过阈值10分钟未恢复。同时收到少量业务方反馈查询响应变慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录集群，首先检查集群整体状态和复制延迟详情。

**观察到的现象**: OB-043, OB-040, OB-034

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag FROM pg_stat_get_wal_receiver();"
```

**关键发现**: `cm_ctl query`显示集群状态为`Degraded`，有一个DN（假设为dn_6002）状态为`Down`。`pg_stat_replication`显示其他存活备DN的`replay_lag`正在持续增长。

**考虑的假设**: A2-RC-03
**排除的假设**: A2-RC-03 (通过后续网络排查排除)

### 排查过程 [T+15m]

聚焦于故障DN（dn_6002）。首先怀疑网络问题，进行排查；然后检查该DN的日志。同时，为了解释延迟持续增长（而不仅仅是阶跃上升），检查主库是否存在可能影响WAL生成或清理的瓶颈。

**观察到的现象**: OB-056, OB-007, OB-009, OB-010

**执行的命令**:

```sql
ping -c 5 <dn_6002_ip>
```

```sql
ssh <dn_6002_ip> 'tail -100 /var/log/messages'
```

```sql
ssh <dn_6002_ip> 'find /gaussdb/data/dn_6002/pg_log -name "*.log" -mmin -30 | xargs tail -50'
```

```sql
gsql -p 25308 -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, n_dead_tup/n_live_tup::float as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 1000 ORDER BY dead_ratio DESC LIMIT 5;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, usename, query, wait_event_type, wait_event, state FROM dbe_perf.session_stat WHERE wait_event_type = 'Lock';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN dbe_perf.session_stat s ON l.pid = s.pid WHERE NOT granted AND mode LIKE '%Exclusive%';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, pid, usename, application_name, state, xact_start, now() - xact_start AS duration, query FROM dbe_perf.session_stat WHERE state = 'active' AND now() - xact_start > interval '1 hour';"
```

**关键发现**: 1. 网络连通性正常，`/var/log/messages`无网络丢包记录。2. DN日志`pg_log`中发现大量"could not read block XXX in file 'base/XXX/XXX': Input/output error"错误，随后进程终止。确认为磁盘I/O错误。3. 主库上发现某核心业务表的死元组比例高达40%。4. 发现一个autovacuum进程在等待`ShareUpdateExclusiveLock`，阻塞它的是一个已运行超过2小时的长查询（持`AccessShareLock`）。

**考虑的假设**: A1-RC-01, B1-RC-06
**排除的假设**: A1-RC-01 (通过内存监控和日志排除)

### 根因确认 [T+35m]

综合所有证据，确认根本原因有两个，并汇聚导致复制延迟持续升高。

**确认根因**: A2-RC-02, B1-RC-06
**证据**: 1. **直接原因(A2-RC-02)**：故障DN（dn_6002）的OS磁盘出现物理坏道，导致数据库进程读写数据文件时发生I/O错误而崩溃（OB-056）。CM检测到后将其下线（OB-040），集群进入降级状态（OB-043）。这直接导致了数据分片处理能力下降和同步路径变化，引发初始的复制延迟。2. **加剧原因(B1-RC-06)**：主库上存在高死元组表，且autovacuum清理进程被长事务阻塞（OB-009, OB-010）。这导致WAL日志中旧版本元组信息无法被及时清理，备库回放时需要处理更多数据，回放效率降低，使得在集群降级的基础上，复制延迟持续恶化（OB-034）。磁盘错误日志和锁等待查询结果互为印证。

### 修复措施

采取紧急恢复和后续优化措施。

**修复操作**:

- 1. **紧急恢复**：联系基础设施团队更换故障DN节点的磁盘。使用`gs_ctl build`从其他正常副本重建该DN数据目录，并`cm_ctl start`将其重新加入集群。
- 2. **解除阻塞**：与业务方协调后，终止阻塞autovacuum的长查询事务（`SELECT pg_terminate_backend(pid)`）。
- 3. **空间回收**：手动对高死元组比例的表执行`VACUUM ANALYZE`。
- 4. **配置优化**：评估并调整`autovacuum_vacuum_cost_limit`和`autovacuum_naptime`，加快高负载表的清理速度。
- 5. **监控加强**：将磁盘SMART健康状态纳入监控，并设置死元组比例告警。
