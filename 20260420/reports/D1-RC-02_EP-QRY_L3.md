# 读写分离路由错误致应用查询频繁超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `'*'`
  - `lock_timeout` = `1min`
  - `hot_standby` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件或应用配置的路由策略错误，将大量读请求路由到备库。备库因自身I/O或CPU资源不足，导致WAL回放速度跟不上主库的WAL发送速度，复制延迟持续升高。
- **OB-034** → **OB-005**: 应用查询被路由到高延迟的备库。由于备库数据落后，查询需要等待相关WAL日志回放完成才能获取到最新数据或释放被主库事务持有的锁，导致查询在备库长时间处于running状态，无实际进展。
- **OB-005** → **OB-010**: 备库上长时间running的查询，可能因为等待主库上未提交事务释放的行锁（通过WAL回放体现），或者备库自身回放进程与用户查询竞争资源，在备库上形成锁等待链。
- **OB-010** → **OB-012**: 备库上的锁等待由于源头是主库未提交的长事务或高延迟，等待时间不可控，最终超过了数据库会话或事务级别的lock_timeout参数设置，导致等待被强制中断。
- **OB-012** → **OB-004**: 锁等待超时后，查询失败并回滚。应用端收到错误后重试，重试的查询可能再次被路由到高延迟备库，经历同样的等待超时过程。从应用视角看，表现为查询响应时间异常升高甚至超时失败。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-004, OB-010
- 排除证据: 通过 `cm_ctl query` 和 `gs_ctl query` 命令确认集群状态稳定，主备角色清晰，无切换记录。查询 `pg_stat_replication` 视图，主备连接正常，`state` 为 `streaming`，未出现双主或旧主未停的情况。同时，检查 `pg_controldata` 中的时间线（Timeline）ID，主备一致，无分叉迹象，排除了脑裂导致数据不一致进而引发查询阻塞的可能性。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心查询接口响应时间（P99）从平时的50ms飙升至超过30秒，并伴随大量超时错误。用户投诉无法正常使用系统。DBA登录数据库，在`dbe_perf.session_history`中观察到大量执行时间超过1分钟的SELECT语句。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先检查主库负载和锁情况。使用 `gsql` 连接主库，查询 `dbe_perf.session_stat_activity` 发现活跃会话数正常，但注意到一些来自应用IP的查询状态为 `idle in transaction`。同时，检查 `dbe_perf.locks` 发现存在行锁等待。初步怀疑是主库长事务阻塞。

但进一步分析，阻塞链的源头事务在备库也有查询在等待。使用 `gsql` 连接备库，发现备库上 `dbe_perf.session_stat_activity` 中存在大量 `active` 状态的SELECT查询，但其 `query_start` 时间很久，实际无进度（`state_change` 无变化）。这些查询正在等待 `Lock` 事件。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, state, query_start, state_change, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT relation::regclass, locktype, mode, granted, pid, wait_event FROM dbe_perf.locks WHERE NOT granted ORDER BY pid;"
```

```sql
gsql -h standby_ip -d postgres -p 5432 -c "SELECT datname, usename, state, query_start, state_change, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' AND query LIKE '%SELECT%';"
```

**关键发现**: 主库存在`idle in transaction`长事务持有锁。备库上大量读查询长时间`active`且等待`Lock`。备库的锁等待源头似乎指向主库未提交的事务。

**考虑的假设**: D1-RC-01, B2-RC-01
**排除的假设**: D1-RC-01 (通过集群状态和复制链路检查排除脑裂), B2-RC-01 (主库行锁阻塞只是表象，需要探究为何备库查询会受主库长事务影响)

### 根因确认 [T+25m]

DBA意识到问题可能出在读写分离和复制延迟上。首先检查主备复制状态。在主库执行查询，发现备库的复制延迟非常大。然后，联系应用团队获取其数据库连接配置，发现其读写分离中间件配置了“读负载均衡”策略，但健康检查机制仅检查备库进程是否存在，未检查复制延迟。当主库有一个长事务未提交时，其产生的锁信息通过WAL传到备库，导致备库上查询相同数据的SELECT被阻塞。而中间件仍将大量读请求分发到该高延迟备库，导致请求堆积并最终超时。

关键证据：1. 备库`replay_lsn`严重落后于主库`sent_lsn`，延迟达数GB。2. 应用连接字符串中读IP指向备库，且中间件日志显示其未将高延迟备库标记为不可用。3. 模拟一个主库长事务，在备库立刻执行查询，再现了`lock_timeout`错误。

**确认根因**: D1-RC-02
**证据**: 1. 主库查询 `SELECT application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;` 显示 `replay_lsn` 落后 `sent_lsn` 超过 1GB。
2. 应用提供的中间件配置截图显示，其读数据源列表包含备库IP，健康检查SQL仅为 `SELECT 1`，未包含类似 `SELECT * FROM pg_stat_replication WHERE replay_lag > interval '10s'` 的延迟检查。
3. 在备库执行 `SELECT * FROM pg_stat_activity WHERE wait_event_type = 'Lock';` 并关联 `pg_locks`，确认等待的锁对应主库上一个未提交的UPDATE事务持有的行锁。

### 修复措施

1. **短期应急**：在应用中间件配置中暂时移除高延迟备库的读IP，将所有读流量切回主库，业务查询立即恢复正常。
2. **修复长事务**：定位并终止主库上持有锁的`idle in transaction`长事务。
3. **优化配置**：修改读写分离中间件的健康检查策略，增加对 `replay_lag` 的检查（例如，延迟超过5秒则标记节点不健康）。调整备库参数，优化其回放性能。
4. **监控增强**：将 `pg_stat_replication.replay_lag` 纳入数据库监控大盘，并设置阈值告警。

**修复操作**:

- 协调应用运维修改中间件配置，下线备库读节点。
- 在主库执行 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat_activity WHERE state = 'idle in transaction' AND xact_start < now() - interval '10 min';`
- 建议并协助开发团队在中间件配置中增加 `SELECT replay_lag FROM pg_stat_replication WHERE client_addr = '备库IP'` 作为健康检查项。
- 在备库调整 `wal_receiver_timeout` 和 `max_standby_streaming_delay` 参数以平衡延迟和可用性。
