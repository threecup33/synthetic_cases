# 应用缓存未失效致备库负载激增与查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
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
  - `synchronous_commit` = `on`
  - `wal_receiver_timeout` = `60s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-04** → **OB-034**: 应用层缓存未失效，导致大量读请求被路由到备库以减轻主库压力。备库因突增的只读负载，其回放进程（WAL Receiver/Apply）资源被挤占，无法及时消费主库发送的WAL日志，导致主备复制延迟（sent_lsn - replay_lsn）持续增大。
- **OB-034** → **OB-004**: 由于主备复制延迟持续升高，应用层读写分离中间件（或应用自身逻辑）在将部分读请求路由到备库时，读到了过时的数据。当应用期望读到最新数据（如刚写入的记录）时，备库数据未更新，导致应用层逻辑需要反复重试查询或等待，从用户视角看表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队报警，多个关键业务查询响应时间从平均50ms飙升至5秒以上，大量用户操作超时。应用日志显示超时集中在查询用户最新交易记录的接口上。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先检查数据库主节点负载和慢查询。通过gsql连接主库，查询dbe_perf.session_history和dbe_perf.statement，发现相关查询在主库执行计划正常，执行时间均在毫秒级，且主库CPU、I/O、锁等待均无异常。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT query, total_time, rows FROM dbe_perf.statement WHERE query LIKE '%SELECT * FROM user_transactions WHERE user_id%' ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT usename, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.global_os_runtime;"
```

**关键发现**: 主库相关查询执行效率正常，无慢SQL堆积。系统资源使用率平稳。

**考虑的假设**: B1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引): 主库执行计划显示使用了索引扫描，执行时间正常，排除索引问题。, B2-RC-01 (等待行锁被其他事务阻塞): pg_stat_activity中未发现相关锁等待，且主库查询执行快，排除锁阻塞。

### 排查过程 [T+25m]

考虑到应用架构为读写分离，读请求可能被路由到备库。DBA登录备库进行检查。发现备库存在大量活跃的只读查询，同时通过系统视图发现主备复制延迟异常高且持续增长。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -h standby_ip -d postgres -p 26000 -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active' AND usename = 'app_user';"
```

```sql
gsql -h standby_ip -d postgres -p 26000 -c "SELECT pid, application_name, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -h standby_ip -d postgres -p 26000 -c "SELECT pg_current_xlog_replay_location() AS replay_lsn, pg_last_xlog_receive_location() AS received_lsn;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

**关键发现**: 备库上活跃的app_user连接数高达300，远超平时。主库pg_stat_get_wal_senders视图显示sent_lsn与备库的replay_lsn差距持续扩大，延迟已达数GB。备库回放进程状态正常，但CPU使用率较高。

**考虑的假设**: E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-02 (备库I/O能力不足): 监控显示备库磁盘I/O使用率和await指标正常，排除I/O瓶颈。, E1-RC-03 (大事务致WAL日志量突增): 检查主库近期无超大事务提交，WAL生成速率平稳。

### 根因确认 [T+40m]

与应用架构师沟通后得知，当天早上发布了一个新版本，其中引入了本地缓存机制（如Redis）用于缓存用户信息。但在缓存失效策略上存在缺陷：当用户信息更新（写主库）后，未能立即或正确失效缓存中的旧数据。导致后续大量读请求因缓存未命中（或命中旧数据后业务逻辑判断需查库），被直接压到了数据库备库。备库突增的只读负载严重挤占了回放进程的CPU资源，导致复制延迟。而应用在查询用户最新交易时，因路由到高延迟的备库，读不到刚写入的数据，引发业务逻辑重试或等待，最终表现为查询响应时间飙升。

**确认根因**: D1-RC-04
**证据**: 1. 应用发布日志与缓存配置变更时间点与故障开始时间吻合。2. 关闭应用本地缓存后，备库连接数迅速下降，复制延迟开始收敛，查询响应时间恢复正常。3. 模拟测试：在主库更新数据后，观察应用缓存内容，确认旧数据未失效。

### 修复措施

修复应用层缓存失效逻辑，确保数据库写操作后能同步或准同步失效相关缓存。临时扩容备库资源并重启备库以快速追平延迟。

**修复操作**:

- 1. 应用回滚或热修复缓存失效逻辑，采用‘写后立即失效’策略。
- 2. 临时调整读写分离中间件策略，将强一致性读请求强制路由到主库。
- 3. 监控备库复制延迟，延迟恢复后逐步放开读流量。
