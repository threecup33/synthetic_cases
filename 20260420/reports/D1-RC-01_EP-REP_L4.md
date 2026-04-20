# 主备集群脑裂导致复制延迟持续升高与查询异常

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_keep_segments` = `1024`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-01** → **OB-035**: 网络抖动导致主备间WAL sender连接频繁断开重连，破坏了稳定的复制流。
- **D1-RC-01** → **OB-048**: 脑裂后，旧主节点继续接受写入，导致其数据页与已切换的新主数据页内容分叉，后续同步时checksum校验失败。
- **OB-048** → **OB-004**: 备库在回放WAL时遇到checksum失败的数据页，需要等待主库重传或触发修复流程，导致回放进程阻塞，进而影响备库上只读查询的响应时间。
- **OB-035** → **OB-038**: WAL sender频繁断开导致逻辑复制槽的LSN位置无法持续向前推进，WAL日志在发送端堆积，形成逻辑复制槽积压。
- **OB-038** → **OB-012**: 逻辑复制槽积压导致主库上需要保留大量未发送的WAL段，这可能会与需要AccessExclusiveLock的VACUUM或DDL操作产生锁冲突，延长锁等待时间。
- **OB-012** → **OB-005**: 关键的系统维护操作（如autovacuum）因等待锁而长时间阻塞，导致依赖这些操作完成的用户事务也出现长时间running无进展。
- **OB-004** → **OB-034**: 备库回放进程因数据页问题而缓慢，导致备库的replay_lsn增长缓慢，与主库的sent_lsn差距持续拉大，表现为复制延迟升高。
- **OB-005** → **OB-034**: 主库上被阻塞的长事务持续产生WAL日志，但备库回放速度因主库锁竞争间接影响（如等待主库的某些资源）而无法跟上，进一步加剧了延迟。

## 误导假设

### 假设 1: D1-RC-02 — 读写分离路由错误读到高延迟备库

- 支持该假设的 OB: OB-004
- 排除证据: 通过检查应用连接串和中间件（如HAProxy）日志，确认报告慢查询的应用会话是直连到主库IP，并未经过读写分离路由。使用 `gsql -h <primary_ip>` 连接后执行 `select inet_server_addr();` 也证实了连接地址为主库。

### 假设 2: D1-RC-03 — 逻辑复制冲突未正确处理

- 支持该假设的 OB: OB-038, OB-005
- 排除证据: 检查逻辑复制状态 `select * from pg_replication_slots;` 和 `pg_stat_replication;`，发现虽然有积压，但`active_pid`不为空，且`conflict_reason`字段为空。进一步查询 `pg_log` 目录下的日志，使用 `grep -i conflict` 过滤，未发现逻辑复制冲突的相关错误记录。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：备库复制延迟（replay_lag）持续超过300秒并不断增长。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

登录备库，检查复制状态和数据库活动。

**观察到的现象**: OB-004, OB-005, OB-048

**执行的命令**:

```sql
gsql -d postgres -c "select pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag from pg_stat_replication;"
```

```sql
gsql -d postgres -c "select usename, datname, query, state, wait_event_type, wait_event from pg_stat_activity where state='active' order by query_start;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log
```

**关键发现**: 1. `pg_stat_replication`显示`replay_lag`巨大且`replay_lsn`长时间未变化，但`sent_lsn`在增长。2. `pg_stat_activity`中有多个`state='active'`的查询，`wait_event_type`为`ClientRead`或`IO`。3. 备库日志中发现大量 "WAL page checksum verification failed" 错误。

**考虑的假设**: D1-RC-02
**排除的假设**: D1-RC-02 (通过检查应用连接和会话来源IP排除)

### 排查过程 [T+30m]

登录主库，检查主库状态、WAL发送、锁和逻辑复制情况。

**观察到的现象**: OB-038, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "select slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn from pg_replication_slots;"
```

```sql
gsql -d postgres -c "select locktype, relation::regclass, mode, granted, pid, query from pg_locks l join pg_stat_activity a on l.pid = a.pid where not granted order by query_start;"
```

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl query -D /gaussdb/data
```

**关键发现**: 1. 逻辑复制槽`confirmed_flush_lsn`远落后于当前`pg_current_wal_lsn()`，积压严重。2. 存在多个等待`AccessExclusiveLock`的会话，被一个`VACUUM`操作阻塞。3. `cm_ctl query`显示当前集群状态正常，但历史告警日志（`/var/log/cm/cm_agent/`）显示在告警发生前有短暂的网络分区告警和一次自动主备切换记录。

**考虑的假设**: D1-RC-03, A3-RC-01
**排除的假设**: D1-RC-03 (通过检查逻辑复制槽状态和日志无冲突记录排除)

### 根因确认 [T+60m]

深入分析网络分区期间的集群行为。检查旧主节点（原Primary，现Standby）的日志和进程。

**执行的命令**:

```sql
ssh old_primary_ip 'tail -200 /gaussdb/data/pg_log/postgresql-*.log | grep -E "FATAL|ERROR|failover|switchover"'
```

```sql
ssh old_primary_ip 'ps aux | grep gaussdb'
```

```sql
ssh old_primary_ip 'gs_ctl status -D /gaussdb/data'
```

**确认根因**: D1-RC-01, A3-RC-01
**证据**: 1. 旧主节点日志显示，在网络抖动期间，它与CM（Cluster Manager）失联，但数据库进程（gaussdb）并未终止，日志中有关键错误："could not connect to the primary server to fetch timeline history file" 之后又有 "database system is ready to accept read-only connections"。2. `ps aux` 显示旧主节点上仍运行着`gaussdb`进程，且`gs_ctl status`显示其角色为`Primary`（而CM认为它是Standby）。3. 对比新旧主节点的`pg_control`文件中的`Latest checkpoint location`和`TimeLineID`，发现不一致，证实了脑裂期间双方都接受了写入。根本原因是网络抖动（A3-RC-01）触发CM选主超时并切换，但旧主进程未完全停止（D1-RC-01），形成脑裂。

### 修复措施

修复脑裂状态，重建复制链路。

**修复操作**:

- 1. 在旧主节点（脑裂节点）上，使用 `gs_ctl stop -D /gaussdb/data -m fast` 强制停止其数据库进程。
- 2. 使用 `gs_basebackup -h <new_primary_ip> -p 5432 -D /gaussdb/data_bak -U repl` 从新主库拉取一份完整的基础备份。
- 3. 停止新主库服务，将旧的数据目录移走，将新的基础备份目录移动为正式数据目录，并配置正确的`replconninfo`指向新主库。
- 4. 启动旧主节点作为新的备库：`gs_ctl start -D /gaussdb/data -M standby`。
- 5. 监控 `pg_stat_replication` 确认复制延迟逐渐减少并恢复正常。
- 6. 复盘网络抖动原因，加固网络链路，并考虑调整CM的故障检测超时参数（如`cma_connect_timeout`）。
