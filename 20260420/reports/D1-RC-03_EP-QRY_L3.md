# 逻辑复制冲突阻塞备库回放，引发主库锁等待及查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `wal_level` = `logical`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制冲突（如唯一键冲突）导致备库回放进程暂停，无法消费WAL，使得逻辑复制槽中的WAL位置（restart_lsn）长时间不推进，产生积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库无法应用主库发送的WAL日志，导致备库的replay_lsn与主库的sent_lsn差距持续拉大，表现为物理复制延迟升高。
- **OB-034** → **OB-005**: 主库上执行的一个大事务（如批量更新）需要等待备库同步完成（取决于synchronous_commit级别），由于备库复制延迟，该事务的提交被阻塞，在pg_stat_activity中显示为长时间running状态。
- **OB-005** → **OB-010**: 该被阻塞的长事务持有了某些表的行锁或表锁，后续其他会话尝试更新或删除这些被锁定的行时，会进入锁等待状态。
- **OB-010** → **OB-004**: 大量并发查询因等待锁资源而排队，整体事务处理时间被拉长，最终表现为应用端感知的查询响应时间异常升高和超时增多。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-034
- 排除证据: 使用 cm_ctl query 和 gsql 分别连接到主备节点，确认集群状态稳定，无切换记录。查询 pg_controldata 显示主备节点的timeline一致，且备库处于streaming状态，未发现双主迹象。同时，应用端查询结果不一致的现象是延迟而非数据分叉，排除了脑裂导致数据分叉的可能性。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心交易查询响应时间（P99）从正常的50ms飙升至5秒以上，大量请求超时。DBA登录监控平台，确认数据库主节点CPU、内存、磁盘IO均正常，但活跃会话数显著增加。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先通过gsql连接主库，检查当前活动会话和锁信息。发现大量会话处于‘active’状态，且存在锁等待链。同时注意到一个UPDATE事务已运行超过10分钟。检查主备复制状态，发现备库延迟高达数GB。初步怀疑是备库延迟导致主库事务提交被卡住。

**观察到的现象**: OB-005, OB-010, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) FROM pg_locks WHERE NOT granted OR pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_locks) ORDER BY granted;"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -h <standby_ip> -d postgres -c "SELECT pg_last_xlog_replay_location();"
```

**关键发现**: 1. 一个pid为5001的UPDATE事务运行了600+秒。2. 多个其他会话在等待pid=5001持有的锁。3. 主库pg_stat_replication显示sent_lsn与备库的replay_lsn差距巨大（延迟数GB）。

**考虑的假设**: D1-RC-01, D1-RC-03, E1-RC-02
**排除的假设**: D1-RC-01 (脑裂)：通过cm_ctl和pg_controldata确认集群状态正常，无双主。

### 根因确认 [T+25m]

排除脑裂后，聚焦于备库延迟的根本原因。登录备库检查回放进程状态和日志。发现备库日志中存在‘ERROR: duplicate key value violates unique constraint’错误，且逻辑复制工作进程（apply worker）状态异常。进一步检查逻辑复制槽状态，确认存在积压。

**确认根因**: D1-RC-03
**证据**: 1. 备库的pg_log日志中明确记录：`ERROR: duplicate key value violates unique constraint "uk_user_email"`，并显示此错误来自‘apply’进程。2. 在主库查询逻辑复制槽状态：`SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;` 发现restart_lsn长时间未变化，confirmed_flush_lsn远落后于当前WAL位置，确认逻辑复制槽积压(OB-038)。3. 该冲突是由于应用在备库上直接插入了与主库逻辑复制流中即将应用的数据具有相同唯一键的记录，导致回放冲突，进程暂停。

### 修复措施

解决逻辑复制冲突，恢复备库回放，从而释放主库被阻塞的事务。

**修复操作**:

- 在备库上，使用gsql连接到订阅所在的数据库，执行 `SELECT * FROM pg_replication_origin_status;` 和 `SELECT * FROM pg_show_replication_origin_status();` 确认冲突位置。
- 根据错误信息，手动在备库处理冲突数据（例如，删除备库上冲突的重复记录，或跳过冲突事务）。具体命令取决于冲突解决策略，例如使用逻辑复制提供的冲突解决函数。
- 处理冲突后，重启备库的逻辑复制应用工作进程或重新推进复制槽：`ALTER SUBSCRIPTION sub1 ENABLE;` (如果订阅被禁用) 或通过系统函数推进。
- 监控主库上被阻塞的长事务（pid=5001）是否完成提交，以及复制延迟是否下降。
- 建立规范，禁止在逻辑复制的目标端直接修改被复制的表，并配置逻辑复制的冲突解决策略（如`conflict_resolution`参数）。
