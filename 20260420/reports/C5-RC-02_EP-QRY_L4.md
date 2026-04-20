# 主备网络带宽因WAL激增饱和导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `1000`
  - `autovacuum_max_workers` = `3`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `wal_sender_timeout` = `60s`
  - `synchronous_commit` = `on`
  - `max_wal_senders` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务高峰期对核心表进行大批量UPDATE/DELETE，产生大量死元组，而autovacuum配置的清理阈值和并发度不足，导致清理速度远低于产生速度。
- **OB-007** → **OB-009**: 高死元组比例触发autovacuum进程对表进行清理，但清理需要获取AccessExclusiveLock，与业务高峰期的DML操作（需要ShareLock）产生锁冲突，导致autovacuum进程等待。
- **OB-009** → **OB-010**: autovacuum进程长时间等待锁，阻塞了后续需要清理其他表的autovacuum worker，同时持有锁的DML事务也可能被其他事务阻塞，形成锁等待链。
- **OB-010** → **OB-005**: 被锁阻塞的DML和查询语句在pg_stat_activity中显示为‘active’但长时间无进展，表现为语句Hang。
- **C5-RC-02** → **OB-034**: 主库因autovacuum清理和业务DML产生大量WAL日志，这些日志需要通过网络同步到备库，导致主备间同步数据量激增。
- **OB-034** → **OB-032**: 激增的WAL同步数据流持续占用主备间的网络带宽，导致网络接口的带宽使用率持续接近物理上限。
- **OB-032** → **OB-005**: 网络带宽饱和导致主库与备库间的心跳、查询结果返回等正常通信也受到严重影响，延迟增加，使得部分涉及跨节点通信或等待备库确认的查询长时间无进展。
- **OB-005** → **OB-004**: 大量语句长时间运行无进展，导致应用端请求堆积，整体查询响应时间（P99）异常升高，触发应用超时告警。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 通过 `gsql -d postgres -c "SELECT pid, application_name, state, query FROM pg_stat_activity WHERE backend_type = 'client backend' AND query LIKE '%COPY%' OR query LIKE '%gs_dump%';"` 查询，未发现正在执行的数据复制或迁移任务。同时检查 `dbe_perf.session_stat_activity` 和操作系统进程 (`ps aux | grep -E '(gs_basebackup|gs_dump)'`)，均未找到相关进程。网络带宽占用与已知的ETL或备份任务时间窗口不匹配。

### 假设 2: C5-RC-03 — 业务查询返回超大结果集

- 支持该假设的 OB: OB-032, OB-004
- 排除证据: 分析慢查询日志 (`pg_log/postgresql-*.log`) 和 `dbe_perf.statement` 视图，未发现返回行数异常多（例如超过百万行）的查询。通过 `gsql -d postgres -c "SELECT sum(tup_sent) FROM pg_stat_database WHERE datname = '业务库名';"` 监控发送的元组数，在告警时段内并无数量级上的突增。网络流量监控显示流量主要由主备间持续的中等大小数据包构成，而非客户端到数据库的突发大流量。

## 诊断过程

### 告警触发 [T+0m]

应用监控显示核心交易接口的P99响应时间从平时的50ms飙升至5秒以上，大量请求超时，用户投诉激增。数据库监控平台显示主库负载（CPU、IO）有轻微上升，但未达到告警阈值。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和锁信息。发现大量活跃查询状态为‘active’，但执行时间已远超平时。同时观察到锁等待。

**观察到的现象**: OB-005, OB-010, OB-007, OB-009

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) as blocked_by FROM pg_locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE NOT granted OR a.pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_locks WHERE NOT granted) ORDER BY granted, pid;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup+1)*100,2) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 1000 ORDER BY dead_ratio DESC LIMIT 5;"
```

**关键发现**: 1. 多个核心业务查询已运行超过2分钟，状态为‘active’，等待事件为‘Lock’。2. 锁信息显示多个autovacuum worker进程正在等待`AccessExclusiveLock`，被业务DML事务阻塞。3. 核心交易表`t_order`的死元组比例高达45%。

**考虑的假设**: B1-RC-06, B3-RC-01
**排除的假设**: B3-RC-01 — 长事务未及时提交持锁。通过检查 `dbe_perf.session_stat_activity` 中事务开始时间 (`xact_start`) 早于查询开始时间 (`query_start`) 且状态为‘idle in transaction’的会话，未发现异常长事务。锁冲突主要发生在autovacuum与活跃DML之间。

### 排查过程 [T+15m]

DBA注意到主备延迟监控告警。同时检查系统层网络指标，发现主备间网卡带宽使用率异常。开始怀疑网络是导致查询卡顿的另一因素。并初步排除了常见的数据迁移和大结果集查询导致带宽满的可能性。

**观察到的现象**: OB-034, OB-032, OB-033

**执行的命令**:

```sql
gsql -d postgres -p 26000 -h 备库IP -c "SELECT now() as now, pg_last_xact_replay_timestamp() as replay_time, now() - pg_last_xact_replay_timestamp() AS replay_lag;"
```

```sql
ssh 主库 "sar -n DEV 1 5 | grep eth0"
```

```sql
ssh 主库 "ping -c 10 备库IP | grep packet"
```

**关键发现**: 1. 备库回放延迟持续在120秒以上且不断增长。2. 主库出口网卡`eth0`的带宽使用率持续在95%以上。3. 网络 ping 测试有轻微丢包（2%），但延迟尚可。4. 结合之前步骤，排除C5-RC-01和C5-RC-03。

**考虑的假设**: C5-RC-01, C5-RC-02, C5-RC-03, C5-RC-04
**排除的假设**: C5-RC-01 — 证据见red_herrings。, C5-RC-03 — 证据见red_herrings。, C5-RC-04 — 网络设备配置近期无变更，且丢包率较低，非主要矛盾。

### 根因确认 [T+25m]

将表膨胀/autovacuum阻塞与网络带宽饱和现象关联分析。检查WAL生成速率和同步状态，确认根本原因。

**确认根因**: C5-RC-02, B1-RC-06
**证据**: 1. 执行 `gsql -d postgres -p 26000 -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn) as sent_lag_bytes, pg_wal_lsn_diff(sent_lsn, write_lsn) as write_lag_bytes, pg_wal_lsn_diff(write_lsn, flush_lsn) as flush_lag_bytes, pg_wal_lsn_diff(flush_lsn, replay_lsn) as replay_lag_bytes FROM pg_stat_replication;"` 显示 `sent_lag_bytes` 巨大且持续增长，说明主库积累了海量未发送的WAL。2. 结合 `OB-007` 和 `OB-009`，确认业务高峰DML和滞后的autovacuum共同导致WAL日志量（包含完整页镜像和元组变更）远超平时。3. 这两个独立根因（WAL激增、锁竞争）汇聚，分别通过饱和网络和阻塞查询，最终共同导致 `OB-004`（查询响应时间升高）。

### 修复措施

采取短期应急和长期优化措施。

**修复操作**:

- 【短期】在业务低峰期，手动对死元比例极高的 `t_order` 表执行 `VACUUM (VERBOSE, ANALYZE) t_order;` 以快速清理死元组，减少后续WAL产生。
- 【短期】临时调整 `autovacuum_vacuum_cost_delay` 为更低值（如 `5ms`），并适当增加 `autovacuum_max_workers`（如从3调到5），加速清理。
- 【短期】与业务侧协调，对引发大量更新的批量操作进行优化，分批次提交。
- 【长期】优化 `autovacuum` 相关参数（`autovacuum_vacuum_scale_factor`, `autovacuum_analyze_scale_factor`），对核心表设置更低的单独阈值。
- 【长期】评估并升级主备间网络链路带宽。
- 【长期】考虑对核心大表启用 `hot_standby_feedback` 以避免备库查询冲突导致复制延迟，但需评估可能带来的表膨胀风险。
