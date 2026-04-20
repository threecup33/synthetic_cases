# 应用缓存雪崩引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-04** → **OB-004**: 应用层缓存未失效，导致大量读请求绕过数据库直接命中缓存，但缓存数据已过期。当应用发现缓存数据版本过旧或强制刷新时，会瞬间向数据库发起大量相同的读请求，这些请求在数据库层面表现为高并发查询，导致数据库查询响应时间升高。
- **OB-004** → **OB-005**: 大量高并发查询涌入数据库，争抢CPU、内存和I/O资源。部分复杂查询或涉及热点数据的查询因资源争抢而执行缓慢，在`pg_stat_activity`中表现为长时间处于‘active’状态且无进展。
- **OB-005** → **OB-034**: 备库的WAL回放进程（WAL replayer）需要等待主库上长时间运行的事务提交后，才能应用相关的WAL日志。主库上大量长时间运行的查询（特别是涉及数据修改的）会持有事务ID，阻塞WAL日志的清理和同步进度，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过5分钟，且延迟曲线呈上升趋势。告警信息来自对`pg_stat_replication`视图的监控。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制链路状态和主库负载。

**观察到的现象**: OB-004, OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT query, state, now() - xact_start AS duration FROM dbe_perf.session_stat_activity WHERE state = 'active' AND now() - xact_start > interval '30 seconds' ORDER BY duration DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. 复制链路正常，备库状态为`streaming`，但`replay_lag`持续增长。2. `pg_stat_activity`显示有大量（>200）`active`状态的会话。3. 存在大量长时间运行（超过2分钟）的简单SELECT查询，查询语句完全相同，均指向某张核心配置表。4. 主库CPU使用率超过80%。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01（网络带宽不足）：检查主备节点间网络监控，带宽使用率正常，无丢包。, E1-RC-02（备库I/O能力不足）：检查备库`iostat`，磁盘util和await均处于低位，排除I/O瓶颈。, E1-RC-03（大事务致WAL日志量突增）：检查`pg_current_wal_lsn()`变化速率和长时间运行的事务，未发现产生大量WAL的UPDATE/DELETE大事务。

### 根因确认 [T+25m]

DBA联系应用运维人员，询问该时间段是否有变更或异常。应用运维反馈，在告警发生前几分钟，重启了应用集群中某个重要服务节点。该服务使用本地内存缓存核心配置数据，缓存失效时间设置为1小时。重启导致该节点的缓存全部失效，重启后该节点瞬间向数据库发起大量请求以重建缓存，而其他未重启的节点缓存数据已过期但未失效，未参与请求。

**确认根因**: D1-RC-04
**证据**: 1. 应用日志确认，在告警时间点，重启的节点日志中集中出现“缓存未命中，从数据库加载”的记录。2. 数据库审计日志或`pg_stat_statements`（如果开启）显示，在延迟开始增长的时间点，对同一张表的完全相同的SELECT查询QPS激增百倍。3. 该现象与‘应用层缓存未及时失效’（部分节点缓存过期）导致‘缓存击穿’，进而引发数据库瞬时高并发的技术逻辑完全吻合。高并发慢查询阻塞了WAL回放，最终体现为复制延迟。

### 修复措施

修复措施分为临时缓解和长期优化。

**修复操作**:

- 【临时】与应用侧协调，在业务低峰期，分批、间隔重启其他应用节点，分散缓存重建压力。
- 【临时】在数据库层面，对涉及的核心配置表查询，通过`gsql`执行`pg_terminate_backend()`终止部分长时间运行的查询，缓解资源争抢。
- 【长期】建议应用架构优化：1. 引入分布式缓存（如Redis），替代本地内存缓存，避免单节点重启引发雪崩。2. 为缓存设置随机过期时间，避免同时失效。3. 实现缓存预热机制，节点启动时不直接穿透数据库。
- 【长期】数据库层面，考虑对核心小表使用`REPLICA IDENTITY FULL`以外的逻辑复制模式以减少WAL量（需评估），并优化相关查询的索引。
