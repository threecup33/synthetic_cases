# 逻辑复制冲突致WAL发送中断引发主备延迟与业务锁超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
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
  - `max_replication_slots` = `10`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制冲突（如主键冲突）导致备库回放进程（walsender）暂停，无法消费主库发送的WAL日志，使得逻辑复制槽中的WAL位置（restart_lsn）停滞不前，日志持续积压。
- **OB-038** → **OB-035**: 逻辑复制槽积压导致主库的WAL发送进程（walsender）因备库长时间无确认而超时，最终被主库强制断开连接，以防止主库WAL无限保留。
- **OB-035** → **OB-005**: WAL发送进程断开后，主库上依赖该复制槽的DDL操作（如DROP TABLE）或VACUUM操作，会因等待复制槽推进而被阻塞，在pg_stat_activity中显示为长时间running状态。
- **OB-005** → **OB-012**: 被阻塞的DDL操作持有AccessExclusiveLock，后续对该表的所有DML操作（INSERT/UPDATE/DELETE）都会因等待该锁而超时，触发lock_timeout错误。
- **OB-012** → **OB-034**: 主库上对关键业务表的DML操作因锁等待超时而失败或重试，导致事务提交变慢，WAL生成速度受影响。同时，由于复制链路中断，备库无法接收新的WAL，sent_lsn与replay_lsn的差距持续拉大，复制延迟监控告警持续升高。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: 使用 cm_ctl query 和 gsql 分别连接主备库，确认集群角色稳定，未发生切换。查询 pg_controldata 显示两库的Timeline ID一致且未递增。检查主备库pg_log均无‘promoting’或‘new timeline’相关日志，排除了脑裂导致数据分叉进而引发复制问题的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发‘主备复制延迟持续升高’告警，延迟曲线从几分钟陡增至数小时。同时，业务应用日志开始出现‘Lock wait timeout’错误。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制状态和集群健康度。

**观察到的现象**: OB-035, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: pg_stat_replication视图为空，表明WAL发送进程已断开。cm_ctl显示集群状态为Normal，主备角色正常。pg_replication_slots显示名为‘sub_app_to_report’的逻辑复制槽状态为active，但restart_lsn在过去几小时内未变化，存在严重积压。

**考虑的假设**: D1-RC-01, D1-RC-03
**排除的假设**: D1-RC-01 (通过检查集群角色和Timeline ID排除脑裂)

### 根因确认 [T+25m]

聚焦逻辑复制槽问题，检查备库回放日志和主库被阻塞的进程。

**确认根因**: D1-RC-03
**证据**: 1. 登录备库，检查pg_log，发现大量错误日志：‘ERROR: duplicate key value violates unique constraint "pk_report_table" on table "report_table"’，确认存在逻辑复制冲突。2. 返回主库，查询pg_stat_activity，发现一个VACUUM进程状态为‘active’，等待事件为‘ReplicationSlotDrop’。该进程因等待逻辑复制槽‘sub_app_to_report’推进而被挂起。3. 该VACUUM进程正试图清理‘report_table’表，并持有AccessExclusiveLock。这正是导致后续业务DML操作锁等待超时(OB-012)的直接原因。根因为备库上的逻辑复制冲突未被应用层或监控正确处理，导致回放停止，进而引发连锁反应。

### 修复措施

解决逻辑复制冲突，恢复复制链路。

**修复操作**:

- 在备库上使用 gsql 连接订阅端数据库，执行 SELECT * FROM pg_replication_origin_status 确认冲突位置。
- 根据业务规则，在备库上手动处理冲突数据（例如，使用逻辑复制提供的冲突解决函数，或跳过有冲突的事务）。
- 在备库上执行 ALTER SUBSCRIPTION sub_app_to_report SKIP (lsn) 跳过已处理的冲突点。
- 观察备库pg_log确认回放恢复，主库pg_stat_replication视图重现WAL发送进程，复制延迟开始下降。
- 建议业务侧完善逻辑复制冲突检测与自动处理机制。
