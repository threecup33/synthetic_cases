# 逻辑复制冲突致备库回放暂停，读写分离查询主库负载激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_replication_slots` = `10`
  - `enable_slot_log` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制订阅端（备库）在应用WAL日志时，遇到主键冲突或唯一约束冲突，导致回放进程暂停，WAL日志无法被消费，逻辑复制槽中的LSN位置停滞不前，造成积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库无法消费主库发送的WAL日志，导致备库的replay_lsn与主库的sent_lsn之间的差距持续增大，表现为物理层面的复制延迟持续升高。
- **OB-034** → **OB-004**: 由于主备复制延迟过高，应用通过读写分离中间件查询备库时，可能读到过期的数据。当应用需要强一致性读时，中间件或应用自身逻辑会改为查询主库，导致主库查询负载突增，响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务查询接口响应时间（P99）从正常的50ms内飙升至5秒以上，大量请求超时。用户投诉系统卡顿。告警信息指向数据库层。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，使用gsql检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-016, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query, now() - xact_start AS duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE usename NOT LIKE 'gs%';"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS delay_bytes FROM pg_replication_slots;"
```

**关键发现**: 1. 主库pg_stat_activity显示大量来自应用中间件的活跃查询，状态为‘active’，但单个查询并不复杂。2. 主库CPU使用率已达80%。3. 发现一个名为‘sub_order_backup’的逻辑复制槽，其delay_bytes高达数十GB，且active状态为‘t’。

**考虑的假设**: B1-RC-10, C1-RC-02, D1-RC-02
**排除的假设**: B1-RC-10 (连接数过高致资源争抢): 检查max_connections和当前连接数，未达到上限。, C1-RC-02 (高并发短查询CPU争抢): 查询确实并发高，但这是结果而非原因，需找到并发突增的源头。, D1-RC-02 (读写分离路由错误读到高延迟备库): 检查中间件配置，路由策略为‘读备库，若延迟>3秒则读主库’。此策略可能触发，但需确认备库延迟原因。

### 根因确认 [T+25m]

DBA登录备库，检查复制状态和逻辑订阅回放进程。

**执行的命令**:

```sql
gsql -d postgres -h standby -c "SELECT pid, usename, application_name, client_addr, state, sync_state, pg_wal_lsn_diff(receiver_replay_location, receiver_flush_location) AS replay_lag_bytes FROM pg_stat_replication;"
```

```sql
gsql -d postgres -h standby -c "SELECT subname, pid, relname, received_lsn, latest_end_lsn, latest_end_time FROM pg_stat_subscription;"
```

```sql
gsql -d postgres -h standby -c "SELECT * FROM pg_logical_slot_peek_binary_changes('sub_order_backup', NULL, 10);"
```

```sql
gsql -d postgres -h standby -c "SELECT * FROM dbe_perf.global_transaction WHERE xact_start > now() - interval '1 hour' AND state = 'idle in transaction';"
```

**确认根因**: D1-RC-03
**证据**: 1. 备库pg_stat_subscription显示，订阅‘sub_order_backup’对应的pid存在，但latest_end_lsn长时间未更新。2. 使用pg_logical_slot_peek_binary_changes查看该复制槽的WAL内容，发现大量INSERT操作。3. 检查备库目标表‘orders_backup’，发现其主键与主库‘orders’表一致。进一步排查发现，凌晨有运维脚本误在备库直接向‘orders_backup’插入了测试数据，导致主库后续通过逻辑复制同步过来的INSERT操作因主键冲突而失败。备库的日志（$GAUSSLOG/pg_log/dn_6001/postgresql-2024-10-01_08*.log）中存在大量‘ERROR: duplicate key value violates unique constraint "orders_backup_pkey"’错误。逻辑复制工作进程因冲突而暂停，导致复制槽积压(OB-038)，进而引发物理复制延迟(OB-034)。

### 修复措施

解决逻辑复制冲突，恢复数据同步。

**修复操作**:

- 1. 在备库停止逻辑订阅：`gsql -d postgres -h standby -c "ALTER SUBSCRIPTION sub_order_backup DISABLE;"`
- 2. 手动处理冲突数据：根据业务规则，删除备库‘orders_backup’表中由误操作产生的重复主键数据。
- 3. 在备库重新启用逻辑订阅：`gsql -d postgres -h standby -c "ALTER SUBSCRIPTION sub_order_backup ENABLE;"`
- 4. 监控复制槽delay_bytes和备库replay_lag，确认延迟开始下降并最终归零。
- 5. 优化运维流程，禁止直接在逻辑复制的目标端进行数据操作，并加强权限管控。
