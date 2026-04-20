# 读写分离路由错误致应用查询超时，根因为备库高延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-02** → **OB-004**: 应用读写分离中间件配置的延迟阈值（如max_replication_lag）过高或未生效，导致部分读请求被错误路由到复制延迟很高的备库。备库数据落后，查询需要等待回放或扫描更多WAL，响应时间显著变长。
- **OB-004** → **OB-005**: 由于备库复制延迟高，部分复杂查询（如涉及多表关联或聚合）在等待回放最新数据或扫描大量未清理的旧版本数据时，长时间处于‘running’状态，无法返回结果，表现为语句hang。
- **OB-005** → **OB-034**: 运维人员收到应用侧关于查询hang的告警后，首先检查数据库状态，通过gsql连接主库，查询dbe_perf.replication_stat或执行`select * from pg_stat_replication;`，发现sent_lsn与replay_lsn差距持续扩大，确认主备复制延迟持续升高，将此作为首要告警现象。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replication lag）持续超过5分钟，且延迟值（sent_lsn - replay_lsn）仍在不断增长。同时，应用侧开始报告部分查询接口响应缓慢或超时。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库节点，首先确认复制状态和备库健康度。检查备库WAL回放进程和网络状况。同时，从应用日志中提取慢查询的SQL和连接信息。

**观察到的现象**: OB-034, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.replication_stat;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_current_wal_lsn();"
```

```sql
ssh standby_node "gsql -d postgres -p 26000 -c \"SELECT pg_last_wal_replay_lsn();\""
```

```sql
gsql -d postgres -p 26000 -c "SELECT datid, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY query_start;"
```

**关键发现**: 1. 主库pg_stat_replication显示备库replay_lsn严重落后于sent_lsn，延迟约500MB。2. 备库上`pg_last_wal_replay_lsn()`确认了高延迟。3. pg_stat_activity显示主库上WAL sender进程状态正常，无网络断开迹象。4. 发现多个来自特定应用服务器IP的查询在备库上长时间处于‘active’状态。

**考虑的假设**: E1-RC-01, E1-RC-02, D1-RC-02
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：检查主备节点间网络监控，带宽使用率正常（<30%），无丢包。, E1-RC-02 (备库I/O能力不足)：检查备库磁盘I/O监控，await和%util指标正常，排除存储瓶颈。

### 根因确认 [T+25m]

进一步分析应用连接。联系应用团队，获取其使用的读写分离中间件（如ShardingSphere）配置。发现其配置的‘读库延迟阈值’（maxReplicationLag）设置为一个非常大的值（如10分钟），且健康检查间隔较长。在备库延迟开始升高但未超过该巨大阈值时，中间件仍将其标记为健康，持续将读请求路由至此备库。这些读请求在旧数据上执行，部分复杂查询因等待或扫描旧版本数据而hang住，加剧了应用感知的延迟。

**确认根因**: D1-RC-02
**证据**: 1. 应用中间件配置截图显示 `maxReplicationLag = 600000ms`。2. 中间件日志显示，在备库延迟达到300秒时，仍将其置于可用读库池。3. 网络抓包分析显示，应用慢查询的TCP连接目的地确实是高延迟备库的IP和端口。

### 修复措施

1. 立即在应用中间件管理界面，手动将高延迟备库从读库池中摘除，将读流量切至主库或其他健康备库。2. 优化中间件配置：将 `maxReplicationLag` 调整为合理的阈值（如5秒），并缩短健康检查间隔。3. 根本解决备库延迟问题：经排查，备库延迟原因为一个未提交的长事务持有旧快照，阻塞了WAL回放。通过 `pg_terminate_backend()` 终止该长事务后，备库延迟迅速消除。4. 待备库延迟恢复正常后，将其重新加入读库池。

**修复操作**:

- 与应用团队协作，修改读写分离中间件配置参数。
- 在备库执行：`gsql -d postgres -p 26000 -c \"SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND xact_start < now() - interval '1 hour';\"`
- 验证备库延迟恢复：`gsql -d postgres -p 26000 -c \"SELECT pg_current_wal_lsn() - pg_last_wal_replay_lsn() AS replication_lag_bytes;\"`
