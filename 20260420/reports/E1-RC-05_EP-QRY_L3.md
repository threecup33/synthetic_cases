# 逻辑复制冲突致WAL积压与磁盘满，引发查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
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
  - `wal_level` = `logical`
  - `max_size_for_xlog_prune` = `0`
  - `enable_slot_log` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 逻辑复制槽订阅端（备库）因数据冲突（如主键冲突）无法应用WAL记录，导致WAL发送进程（wal sender）持续发送但备库回放进程（wal receiver/apply）卡住，WAL在发送端（主库）的逻辑复制槽中持续积压，无法被清理。
- **OB-038** → **OB-025**: 逻辑复制槽积压意味着对应的WAL文件（位于pg_xlog或pg_wal目录）无法被pg_replication_slot_advance()推进，也无法被正常归档或删除。随着主库持续产生新WAL，旧WAL因被积压的复制槽引用而无法回收，导致WAL目录占用空间持续快速增长。
- **OB-025** → **OB-024**: WAL目录（通常与数据目录在同一文件系统）的异常增长直接消耗了文件系统的可用空间，导致该数据盘的整体使用率迅速攀升并超过告警阈值（如90%）。
- **OB-024** → **OB-031**: 磁盘使用率过高（接近100%）时，文件系统为分配新空间所需的元数据操作（如扩展inode表、查找空闲块）变得极其耗时，且可能触发文件系统的空间回收机制，导致所有I/O操作（包括读写数据页）的等待时间（await）显著增加，表现为存储读写延迟突增。
- **OB-031** → **OB-004**: 存储读写延迟的突增直接影响所有需要磁盘I/O的数据库操作。即使是原本较快的查询，也因等待从磁盘读取数据页或写入脏页而变得缓慢，整体查询响应时间异常升高，用户端感知为应用超时。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA通过`gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"`检查主备复制状态，发现sent_lsn与flush_lsn差距不大，但flush_lsn与replay_lsn差距持续扩大，且备库回放进程状态为‘pause’。同时，使用`iftop`或`sar -n DEV`监控主备间网络流量，发现带宽利用率远未达到上限（<30%）。这表明延迟主要发生在备库的WAL应用（回放）环节，而非网络传输环节，因此排除了网络带宽不足的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，称核心交易业务的多个查询接口响应时间从平均50ms飙升到5秒以上，大量请求超时，用户投诉激增。监控大盘显示数据库主节点（Primary）的查询平均响应时间（avg_query_time）指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和资源状态。
1. 使用`gsql`连接数据库，查询`dbe_perf.session_history`和`pg_stat_activity`，发现大量活跃查询的状态为‘active’，但等待事件多为‘DataFileRead’或‘DataFileWrite’，而非锁等待。
2. 检查系统资源，使用`df -h`发现数据目录所在磁盘使用率已达98%。
3. 进一步定位大空间占用目录，使用`du -sh $GAUSSDATA/pg_xlog/`发现WAL目录大小异常，远超正常范围。
4. 怀疑复制或归档异常导致WAL堆积。检查主备复制状态和逻辑复制槽。

**观察到的现象**: OB-024, OB-025, OB-038, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' LIMIT 10;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog/
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

**关键发现**: 1. 磁盘使用率98%，WAL目录占用超过500GB。2. 存在一个名为‘sub_order_sync’的逻辑复制槽，其confirmed_flush_lsn远落后于当前WAL写入位置（pg_current_wal_insert_lsn()），且restart_lsn长时间未推进。3. 物理流复制状态显示sent_lsn与flush_lsn接近，但flush_lsn与replay_lsn差距巨大，备库回放进程状态为‘pause’。初步判断是逻辑复制槽积压导致WAL无法清理。

**考虑的假设**: E1-RC-01, E1-RC-05
**排除的假设**: E1-RC-01：通过检查网络带宽利用率和复制状态sent_lsn与flush_lsn的接近程度，排除了网络带宽不足导致同步延迟的假设。

### 根因确认 [T+25m]

DBA登录备库，检查逻辑复制回放进程的详细状态和错误日志。
1. 在备库上查询逻辑复制工作进程状态。
2. 检查备库的pg_log日志，寻找与逻辑复制订阅‘sub_order_sync’相关的错误信息。

**执行的命令**:

```sql
gsql -d postgres -h standby_host -c "SELECT pid, application_name, state, sync_state, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name='sub_order_sync';"
```

```sql
grep -A 5 -B 5 "sub_order_sync" /gaussdb/data/pg_log/postgresql-*.log | tail -50
```

**确认根因**: E1-RC-05
**证据**: 在备库的日志中发现了明确的错误记录：`ERROR: duplicate key value violates unique constraint "orders_pkey"`，并提示`DETAIL: Key (order_id)=(123456) already exists.`。这表明逻辑复制订阅在应用来自主库的INSERT操作时，遇到了主键冲突。由于订阅配置中未设置`skip_conflict`或冲突处理规则，回放进程（apply worker）因错误而暂停，导致整个逻辑复制流卡住。主库上对应的逻辑复制槽因此无法推进，引用的WAL文件无法被删除，最终引发磁盘空间耗尽和I/O性能劣化的连锁反应。

### 修复措施

采取紧急措施恢复空间和业务，然后根本性解决冲突问题。

**修复操作**:

- 1. 【紧急恢复】在主库上，临时跳过冲突的WAL位置以释放复制槽和WAL空间：`gsql -d postgres -c "SELECT pg_replication_slot_advance('sub_order_sync', pg_current_wal_insert_lsn());"`。执行后观察WAL目录空间开始释放，磁盘使用率下降。
- 2. 【处理冲突】在备库上，根据业务逻辑决定冲突数据的处理方式。本例中，经与应用确认，冲突数据可忽略。在备库上执行：`gsql -d postgres -c "ALTER SUBSCRIPTION sub_order_sync SKIP (lsn = '冲突开始的LSN位置');"` 以跳过该冲突事务。
- 3. 【恢复复制】跳过冲突后，逻辑复制apply worker自动恢复。通过`gsql -d postgres -h standby_host -c "ALTER SUBSCRIPTION sub_order_sync ENABLE;"`确保订阅启用。
- 4. 【预防措施】评估并调整逻辑复制订阅的配置，考虑设置`skip_conflict`参数或在订阅端创建冲突解决规则。加强监控，对逻辑复制槽的延迟（confirmed_flush_lsn滞后）和备库回放错误日志设置告警。
