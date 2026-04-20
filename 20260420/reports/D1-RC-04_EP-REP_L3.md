# 应用缓存失效引发锁超时，连锁反应导致主备复制延迟激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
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
  - `wal_level` = `logical`
  - `max_connections` = `1000`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-04** → **OB-004**: 应用层缓存未失效，导致大量读请求绕过缓存直接访问数据库，数据库负载激增，查询响应时间变长。
- **OB-004** → **OB-010**: 大量突增的并发查询（特别是包含更新的查询）争抢同一数据行的锁资源，导致锁等待队列形成。
- **OB-010** → **OB-012**: 锁等待队列过长，部分事务等待锁的时间超过了数据库配置的 lock_timeout 参数，导致这些事务被强制中止并回滚。
- **OB-012** → **OB-038**: 被中止的事务在逻辑复制槽中产生了WAL日志，但其最终状态为回滚。备库需要等待这些事务的最终状态确认才能安全应用WAL，导致逻辑复制槽的LSN位置无法向前推进，造成积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着主库需要保留更多的WAL日志文件，备库的replay_lsn落后于主库的sent_lsn，且差距持续增大，表现为复制延迟持续升高。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-034
- 排除证据: 使用 cm_ctl 查询集群状态 (cm_ctl query -Cvid) 显示集群状态正常，只有一个主DN和一个备DN，无其他节点声称自己是主节点。检查 pg_controldata 和备库的接收日志，未发现‘database system was interrupted; last known up at’这类异常时间点或双主写入的冲突WAL记录。主备网络连接稳定，未发生切换事件。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发‘主备复制延迟持续升高’告警，延迟从正常的毫秒级在10分钟内增长到超过5分钟，且仍在上升。

**观察到的现象**: OB-034

### 排查过程 [T+15m]

登录主库，首先检查复制状态和网络。排除网络带宽问题后，怀疑是备库回放慢或主库WAL产生过快。检查发现逻辑复制槽有积压。同时，应用团队反馈部分前端页面加载缓慢，报错增多。

**观察到的现象**: OB-034, OB-038, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: 1. 主备连接正常，但replay_lsn远落后于sent_lsn。2. 存在一个逻辑复制槽，其confirmed_flush_lsn严重滞后于当前WAL写入位置。3. 数据库中存在大量‘active’状态的会话。4. 死元组比例正常，排除autovacuum问题。初步怀疑是逻辑复制冲突或大事务导致。

**考虑的假设**: D1-RC-01, E1-RC-03, E1-RC-05
**排除的假设**: D1-RC-01 (通过集群状态和日志排除脑裂), E1-RC-03 (检查未发现运行时间极长的事务)

### 根因确认 [T+45m]

深入分析活跃会话和锁信息。发现大量会话在等待同一个表的行锁，并且有大量‘idle in transaction’会话，其查询是更新用户会话信息的语句。检查数据库日志，发现大量‘canceling statement due to lock timeout’错误。与应用团队沟通得知，半小时前他们重启了所有应用服务器，导致本地缓存全部失效。

**确认根因**: D1-RC-04
**证据**: 1. 查询锁等待和超时日志：gsql -d postgres -c "SELECT relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted;" 和检查 pg_log 中的 lock timeout 记录。2. 应用日志确认在 T+0m 时间点有大规模重启。3. 业务逻辑确认：用户登录态校验会先读缓存，缓存失效后直接查询并更新数据库中的‘last_active’时间戳，高并发下对同一用户行的更新产生锁竞争。锁等待超时的事务回滚，其产生的WAL在逻辑复制槽中形成‘空洞’，阻塞了备库的回放进度。

### 修复措施

根本解决需要优化应用缓存架构和数据库访问模式。临时措施是缓解锁竞争和清理复制槽。

**修复操作**:

- 1. 与应用团队协作，紧急为热点更新语句增加重试机制和更细粒度的锁（如使用SELECT ... FOR UPDATE SKIP LOCKED处理非关键更新）。
- 2. 临时调整涉及表的逻辑复制冲突处理参数（logical_decoding_work_mem），加速逻辑解码进程。
- 3. 在业务低峰期，评估后安全地清理并重建逻辑复制槽（注意：此操作会导致逻辑备库数据重建）。
- 4. 建议应用层引入分布式缓存（如Redis），并实现缓存预热和灰度失效策略，避免缓存雪崩。
