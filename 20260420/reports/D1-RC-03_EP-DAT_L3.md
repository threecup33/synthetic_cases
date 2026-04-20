# 逻辑复制冲突未处理导致备库延迟、主库查询挂起并触发checksum告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制槽订阅端（备库）因冲突无法应用WAL，导致WAL在发布端（主库）的逻辑复制槽中持续积压，无法推进LSN。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库无法消费主库的WAL，导致备库的replay_lsn持续落后于主库的sent_lsn，表现为复制延迟持续升高。
- **OB-034** → **OB-035**: 当备库长时间无法推进回放，主库的WAL sender进程会因备库的接收窗口（receive window）满而阻塞，最终可能因超时（wal_sender_timeout）或网络保活失败而断开连接。
- **OB-035** → **OB-005**: WAL sender进程断开后，主备复制链路中断。此时若有业务查询访问涉及逻辑复制冲突的表，可能会因等待某些内部锁（如与WAL写入或复制状态相关的锁）而长时间挂起，表现为语句running无进展。
- **OB-005** → **OB-048**: 长时间挂起的查询可能持有事务ID，阻塞了后续的autovacuum对死元组的清理。死元组堆积导致表膨胀，在后续的checkpoint或读操作中，数据库尝试读取已被标记为删除但物理空间未回收的数据页时，可能因页内数据结构的混乱而触发checksum校验失败告警（这是一种由逻辑错误间接引发的物理层面异常提示）。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: 通过 `cm_ctl query` 和 `gs_ctl query` 命令检查集群状态，确认当前只有一个主节点（Primary）在线，且所有备节点（Standby）状态正常，未发现双主或旧主未停止的情况。同时，检查 `pg_controldata` 中的时间线（Timeline）历史，未发现异常分叉。因此排除脑裂导致数据不一致的可能。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库节点 `pg_log/` 目录下出现 `FATAL` 级别日志，报告在读取某用户表时发生数据页checksum校验失败（OB-048）。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录主库，首先检查集群状态和当前活动会话。发现一个异常：多个查询会话状态为‘active’，但执行时间已超过半小时，且等待事件与WAL写入或锁相关（OB-005）。同时，检查主备复制状态，发现备库延迟极大（OB-034），且主库的WAL sender进程状态间歇性为‘disconnected’（OB-035）。

**观察到的现象**: OB-005, OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, now() - xact_start AS xact_duration, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-11-15_*.log | grep -E '(sender|disconnect|delay)'
```

**关键发现**: 1. 发现3个长查询卡住，等待事件为‘Lock’。2. `pg_stat_replication` 显示 `replay_lag` 巨大，`state` 偶尔从 `streaming` 变为空（断开）。3. 日志中有 `wal sender process (PID XXXX) was terminated by signal: Broken pipe` 记录。

**考虑的假设**: D1-RC-01, D1-RC-03
**排除的假设**: D1-RC-01 (通过集群状态和Timeline检查排除脑裂)

### 根因确认 [T+45m]

深入排查复制延迟和WAL sender断开的原因。检查逻辑复制状态，发现用于业务订阅的逻辑复制槽存在严重积压（OB-038）。进一步在备库（逻辑订阅端）的日志中，发现大量 `ERROR: duplicate key value violates unique constraint` 错误，表明存在逻辑复制冲突，且冲突处理策略（如配置的`conflict_resolution`）可能未生效或处理失败，导致应用进程停止，WAL无法消费。

**确认根因**: D1-RC-03
**证据**: 1. 主库执行 `SELECT slot_name, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS lag_bytes, active FROM pg_replication_slots;` 显示逻辑复制槽 `sub_app` 的 `lag_bytes` 超过100GB，`active` 为 `f`。2. 备库日志 `/gaussdb/data/db2/pg_log/postgresql-2024-11-15_*.log` 中连续出现唯一键冲突错误，对应主库对某表的UPDATE操作，但备库该行已被另一渠道修改。3. 检查订阅定义 `gsql -d sub_db -c "SELECT subname, subconninfo, subpublications FROM pg_subscription;"` 确认未设置有效的 `conflict_resolution` 参数。

### 修复措施

解决逻辑复制冲突，恢复数据同步和业务查询。

**修复操作**:

- 1. 在备库（订阅端）暂停订阅：`gsql -d sub_db -c "ALTER SUBSCRIPTION sub_app DISABLE;"`
- 2. 根据业务规则，手动处理冲突数据：在备库定位冲突行，决定保留主库数据或备库数据，并执行相应的 `INSERT` 或 `UPDATE` 进行修正。
- 3. 在备库跳过冲突的LSN位置（谨慎操作）：`gsql -d sub_db -c "ALTER SUBSCRIPTION sub_app SKIP (lsn 'X/Y');"`
- 4. 重新启用订阅：`gsql -d sub_db -c "ALTER SUBSCRIPTION sub_app ENABLE;"`
- 5. 观察 `pg_replication_slots` 和 `pg_stat_replication`，确认积压下降，延迟减少，WAL sender恢复连接。
- 6. 终止主库被挂起的查询会话（`SELECT pg_terminate_backend(pid);`），业务查询恢复。
- 7. 为预防未来冲突，评估并修改订阅配置，例如设置 `conflict_resolution = 'apply_remote'` 或在应用层避免双向写入。
