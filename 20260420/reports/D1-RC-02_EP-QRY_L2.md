# 读写分离路由缺陷导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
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
  - `synchronous_commit` = `on`
  - `max_connections` = `1000`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件或应用配置的路由策略存在缺陷，未能正确感知备库的复制延迟，将只读查询错误地路由到了延迟较高的备库。备库数据落后，导致查询需要等待数据回放或读取陈旧数据时产生额外延迟。
- **OB-034** → **OB-005**: 当查询被路由到高延迟备库时，如果查询涉及的数据页在备库尚未回放（apply），查询进程会被阻塞，等待WAL回放进程将相关数据变更应用到备库。在pg_stat_activity中，该查询会显示为‘active’但长时间无进展。
- **OB-005** → **OB-004**: 由于查询在备库被回放进程阻塞，其实际执行时间远超正常情况。从客户端视角看，查询响应时间（RT）出现异常升高，最终可能触发应用端的超时告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个面向用户的只读查询接口响应时间（P99）从平时的50ms飙升至5秒以上，触发应用超时。告警集中在几个特定的业务查询上。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前负载和慢查询。发现主库负载正常，通过gsql连接主库查询dbe_perf.statement_history和pg_stat_activity，未发现对应慢SQL在执行或大量锁等待。怀疑问题可能出在只读备库上。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, application_name, state, query, now() - query_start AS duration FROM pg_stat_activity WHERE state = 'active' AND query LIKE '%关键业务表%' ORDER BY duration DESC;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.statement_history WHERE query LIKE '%关键业务表%' ORDER BY start_time DESC LIMIT 10;"
```

**关键发现**: 主库pg_stat_activity中未发现长时间运行的对应查询。statement_history显示这些查询在主库的执行时间正常（约30ms）。

**考虑的假设**: B1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：主库执行计划正常，执行时间短，排除索引问题。, B2-RC-01 (等待行锁)：主库未发现锁等待，且只读查询不应在备库等待行锁，初步排除。

### 根因确认 [T+25m]

DBA登录两个备库进行检查。在备库1的pg_stat_activity中发现了大量处于‘active’状态的对应慢查询，且持续时间很长。进一步检查备库的复制状态，发现备库1的复制延迟非常高。同时，检查应用连接池和读写分离中间件（如ShardingSphere）的配置与日志，发现其路由策略为简单的轮询，未集成对备库复制延迟的健康检查。

**确认根因**: D1-RC-02
**证据**: 1. 在备库1执行 `gsql -d postgres -p 5433 -c "SELECT pg_last_xlog_receive_location(), pg_last_xlog_replay_location(), pg_last_xact_replay_timestamp();"` 并与主库的 `pg_current_xlog_location()` 对比，计算得出复制延迟超过300秒。2. 在备库1执行 `gsql -d postgres -p 5433 -c "SELECT datname, pid, query, now() - query_start AS duration, wait_event_type, wait_event FROM pg_stat_activity WHERE query LIKE '%关键业务表%' AND state = 'active';"`，发现查询状态为active，wait_event_type为'Activity'，wait_event为'WalSenderMain'，表明查询在等待WAL发送方（实为等待本地回放）。3. 检查中间件配置，确认其将50%的读流量通过轮询分发到了高延迟的备库1，且无延迟剔除机制。

### 修复措施

修复措施分为临时和长期。

**修复操作**:

- 【临时】在读写分离中间件配置中，手动将高延迟的备库1从读库列表中摘除，将读流量全部导向主库和健康的备库2。
- 【临时】排查导致备库1高延迟的原因（发现是磁盘I/O瓶颈），进行优化。
- 【长期】升级读写分离中间件或修改应用配置，集成对备库`pg_last_xact_replay_timestamp()`的检查，实现基于复制延迟的智能路由和故障剔除。设置延迟阈值（如10秒），超过阈值的备库不参与读负载均衡。
- 【长期】加强备库监控，对`OB-034 (主备复制延迟持续升高)`设置告警。
