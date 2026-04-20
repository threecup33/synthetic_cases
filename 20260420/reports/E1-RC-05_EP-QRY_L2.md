# 逻辑复制冲突致备库回放停滞，引发读查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_keep_segments` = `1024`
  - `max_replication_slots` = `10`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 逻辑复制冲突（例如，在订阅端对已复制的行执行了UPDATE/DELETE操作）导致备库的apply进程暂停，无法消费WAL日志，使得逻辑复制槽中的LSN位置长期不推进，WAL日志在发布端持续堆积，表现为逻辑复制槽积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库的apply进程停滞，无法追平主库发送的WAL日志位置（sent_lsn）。主库持续产生新的WAL，而备库的replay_lsn停滞不前，导致主备之间的LSN差距（replay_lag）持续增大，表现为复制延迟持续升高。
- **OB-034** → **OB-004**: 在分布式GaussDB中，CN节点将读查询路由到备DN以分担负载。当备DN复制延迟持续升高时，其数据状态落后于主DN。CN路由到该备DN的读查询可能无法读取到最新的已提交数据（取决于事务隔离级别），或者因为备库回放进程占用资源导致查询响应变慢，最终表现为应用端查询响应时间异常升高或超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务模块的查询接口平均响应时间从正常的50ms飙升至超过2秒，大量请求超时。用户投诉系统卡顿。DBA登录监控平台，发现主要慢查询都指向同一个业务数据库。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先使用gsql连接到出现慢查询的CN节点，查询dbe_perf.session_history和dbe_perf.statement_history，确认慢查询语句并分析其执行计划，未发现异常（如全表扫描）。同时检查主DN负载（CPU、IO、锁），均在正常范围。怀疑问题出在读路由的备DN上。

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_history WHERE start_time > now() - interval '10 minutes' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT query, dbname, cpu_time, execution_time FROM dbe_perf.statement_history WHERE query_start_time > now() - interval '10 minutes' ORDER BY execution_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT pg_stat_get_backend_idset() AS pid, pg_stat_get_backend_activity(pid) AS query FROM (SELECT unnest(pg_stat_get_backend_idset()) AS pid) WHERE pg_stat_get_backend_activity(pid) LIKE '%关键业务表%';"
```

**关键发现**: 慢查询语句本身执行计划正常，且在主DN上执行很快。但发现大量查询被路由到了同一个备DN（dn_6002_6003）上。

**考虑的假设**: B1-RC-01, C4-RC-01
**排除的假设**: B1-RC-01: 执行计划分析显示关键查询使用了索引，并非全表扫描。, C4-RC-01: 检查备DN的磁盘I/O监控（iostat），await和%util指标正常，排除存储性能瓶颈。

### 根因确认 [T+25m]

DBA将排查重点转向备DN的状态。首先检查该备DN的复制状态，发现其复制延迟极高且不断增长。进一步检查逻辑复制状态，发现有一个逻辑复制槽的restart_lsn长时间未推进，确认存在积压。查询系统日志，发现该逻辑复制订阅的apply进程因冲突而暂停。

**执行的命令**:

```sql
gsql -h dn_6002 -p 40000 -d postgres -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_delay;"
```

```sql
gsql -h dn_6002 -p 40000 -d postgres -c "SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -h dn_6002 -p 40000 -d postgres -c "SELECT pid, application_name, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
ssh root@dn_6002 "grep -A 5 -B 5 'conflict' /gaussdb/data/dn_6002/pg_log/postgresql-$(date +'%Y-%m-%d').log"
```

**确认根因**: E1-RC-05
**证据**: 1. 查询显示备DN `dn_6002` 的 `replication_delay` 超过1小时。2. 逻辑复制槽 `sub_to_bi` 的 `restart_lsn` 在2小时内未变化，而主库的 `pg_current_wal_lsn()` 已远超此值，确认积压(OB-038)。3. 主库的 `pg_stat_replication` 视图显示，到该备库的 `sent_lsn` 与 `replay_lsn` 差距巨大(OB-034)。4. 备库日志中明确记录：`ERROR: duplicate key value violates unique constraint "pk_business_table" ... CONTEXT: logical replication apply worker for subscription "sub_to_bi"`。这表明在备库（订阅端）有人为或程序错误地对已复制的数据行执行了INSERT操作，导致唯一键冲突，apply进程停止。

### 修复措施

解决逻辑复制冲突，恢复备库回放，消除复制延迟。

**修复操作**:

- 在备库（订阅端）使用gsql连接，执行 `SELECT * FROM pg_replication_origin_status;` 确认冲突原点。
- 根据错误信息，定位冲突的具体行和数据。在确保业务逻辑允许的前提下，在订阅端手动删除或更新造成冲突的行。命令示例：`DELETE FROM public.business_table WHERE id = <冲突ID>;`
- 在订阅端重启逻辑复制apply worker：`ALTER SUBSCRIPTION sub_to_bi DISABLE; ALTER SUBSCRIPTION sub_to_bi ENABLE;`。
- 监控 `pg_replication_slots` 和 `pg_stat_replication`，确认 `restart_lsn` 开始推进，`replay_lsn` 逐渐追近 `sent_lsn`，复制延迟下降。
- 通知应用团队，严格禁止在逻辑复制的订阅端直接修改来自发布端的表数据。建立监控告警，对逻辑复制槽的积压和复制延迟设置阈值。
