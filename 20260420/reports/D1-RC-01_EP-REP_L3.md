# 主备切换后旧主未停引发脑裂，锁阻塞导致复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `lock_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-01** → **OB-035**: 网络闪断后，CM（Cluster Manager）触发主备切换，但旧主节点进程未完全停止，其WAL sender进程仍尝试向原备库发送WAL，而新主库的WAL sender进程也向新备库发送WAL，导致网络中存在两个WAL发送源，旧主的WAL sender进程因无法连接到正确的接收方而断开。
- **OB-035** → **OB-004**: 旧主节点上的WAL sender进程断开后，其状态异常，导致该节点上的部分后台进程（如autovacuum）或用户会话在处理涉及WAL的元数据操作时，可能因等待WAL相关资源而阻塞，进而影响该节点上其他查询的响应时间。
- **OB-004** → **OB-005**: 查询响应时间升高，部分会话因等待资源（如锁、WAL写入）而长时间处于‘active’状态，在pg_stat_activity中表现为长时间running但无进展。
- **OB-005** → **OB-010**: 长时间running的会话可能持有锁（如AccessExclusiveLock）未释放，阻塞其他需要获取相同锁的DML或DDL操作，导致锁等待链出现。
- **OB-010** → **OB-034**: 新主库上的DDL操作（如truncate、create index）被旧主库上未完全停止的进程持有的锁阻塞，导致新主库的WAL生成和发送延迟，进而使得新备库的WAL接收和回放延迟持续升高。

## 误导假设

### 假设 1: D1-RC-02 — 读写分离路由错误读到高延迟备库

- 支持该假设的 OB: OB-034
- 排除证据: DBA检查了应用连接串和中间件（如HAProxy）的配置，确认读请求均指向主库IP。同时，在备库上执行 `SELECT pg_last_xlog_replay_location() - pg_last_xlog_receive_location();` 确认备库回放延迟确实存在，且备库的 `pg_stat_replication` 视图显示 `sent_lsn` 与 `replay_lsn` 差距持续增大，证明延迟是物理复制层面的，而非路由错误导致的逻辑延迟感知。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主备复制延迟持续超过5分钟，且延迟值仍在不断增长。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录新主库（假设为node1），检查复制状态和集群状态。

**观察到的现象**: OB-034, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 26000 -c "SELECT datname, pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

**关键发现**: 1. `pg_stat_replication` 显示备库（node2）的 `replay_lsn` 严重落后于 `sent_lsn`，且差距在扩大。2. `cm_ctl query` 显示当前集群主节点为node1，备节点为node2，状态正常。3. `pg_stat_activity` 发现有几个`autovacuum`进程和用户会话的`state`为`active`，但`query_start`时间很早，查询语句无进展。

**考虑的假设**: D1-RC-02, D1-RC-01
**排除的假设**: D1-RC-02：通过检查应用连接配置和中间件日志，确认读流量未错误路由到备库。备库的物理延迟是真实存在的。

### 根因确认 [T+25m]

深入分析长时间running的会话和锁信息，并检查旧节点状态。

**确认根因**: D1-RC-01
**证据**: 1. 在新主库node1上查询锁等待：`gsql -d postgres -p 26000 -c "SELECT pg_blocking_pids(pid), pid, mode, locktype, relation::regclass, granted FROM pg_locks WHERE NOT granted;"` 发现一个`AccessExclusiveLock`锁等待，被阻塞的进程是一个`CREATE INDEX`操作。
2. 查询阻塞者PID的来源：`gsql -d postgres -p 26000 -c "SELECT client_addr FROM pg_stat_activity WHERE pid=<blocking_pid>;"` 发现阻塞进程的client_addr指向旧主库（原node1，现应已降级）的IP。
3. 登录原主库（旧node1）所在服务器，发现GaussDB进程仍在运行：`ps aux | grep gaussdb`。
4. 在旧node1上查询：`gsql -d postgres -p 5432（旧端口） -c "SELECT * FROM pg_stat_replication;"` 返回空，说明其WAL sender进程已断开。同时查询其`pg_stat_activity`，发现大量`idle in transaction`和`active`状态的老会话。
5. 结合CM日志 `/var/log/cm/cm_agent/run.log`，发现之前有一次网络抖动触发了主备切换，但旧主库的停止命令（`cm_ctl stop`）因进程某个子线程卡住而未完全生效，导致脑裂。旧主库上的长事务持有了表锁，阻塞了新主库上的DDL，进而阻塞了WAL的推进，导致对新备库的复制延迟。

### 修复措施

强制停止旧主库进程，解除锁阻塞，恢复复制。

**修复操作**:

- 在原主库（旧node1）服务器执行强制停止命令：`cm_ctl stop -D $GAUSSDATA -m immediate -f`。
- 确认旧node1进程完全退出后，在新主库node1上，使用 `SELECT pg_terminate_backend(<blocking_pid>);` 终止因旧主库连接而残留的阻塞会话（如果还存在）。
- 观察新主库node1的 `pg_stat_replication`，确认 `sent_lsn` 开始向 `replay_lsn` 追赶，延迟逐渐减少。
- 复查CM配置和监控，确保进程停止超时时间配置合理，并增加对“双主”脑裂场景的监控告警。
