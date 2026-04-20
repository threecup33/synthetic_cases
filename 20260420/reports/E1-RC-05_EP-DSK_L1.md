# 逻辑复制冲突致WAL积压，触发主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_replication_slots` = `10`
  - `max_wal_size` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 备库在应用逻辑复制流时，遇到主库已删除但备库仍尝试插入的唯一键冲突，导致回放进程暂停。由于冲突未被自动处理或手动解决，WAL日志在备库无法被消费，逻辑复制槽中的LSN位置停滞不前，发送端持续保留并发送WAL，造成逻辑复制槽内WAL日志持续积压。
- **OB-038** → **OB-024**: 逻辑复制槽积压导致主库的pg_replslot目录下，对应此复制槽的WAL段文件无法被清理。这些WAL文件持续占用磁盘空间，随着主库业务持续产生新的WAL，积压的WAL文件越来越多，最终导致存放数据目录的磁盘分区使用率超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库（Primary）节点数据目录所在磁盘分区使用率达到95%，超过90%的告警阈值。告警信息显示磁盘空间在过去2小时内快速增长。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主库节点，首先检查数据目录下各子目录大小，发现`pg_replslot`目录异常巨大，占用了超过50GB空间。使用`du`命令确认。接着检查复制状态，使用gsql连接数据库，查询逻辑复制槽状态。

**观察到的现象**: OB-038

**执行的命令**:

```sql
du -sh /gaussdb/data/db1/pg_replslot/
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

**关键发现**: 发现一个名为`sub_app_order`的逻辑复制槽，其`restart_lsn`与`confirmed_flush_lsn`差距巨大，超过50GB WAL空间。`pg_stat_replication`视图中对应此槽的WAL发送进程状态为`streaming`，但备库回放进程似乎无进展。登录备库检查回放状态，发现存在逻辑复制worker，但状态异常。

**考虑的假设**: C3-RC-05, E1-RC-03
**排除的假设**: C3-RC-05（日志文件无限增长）：检查`pg_log`目录大小正常，排除。, E1-RC-03（大事务致WAL日志量突增）：查询`pg_current_xlog_location`与复制槽`restart_lsn`的差距，发现主库当前WAL位置已远超`restart_lsn`，说明不是当前事务导致，而是历史WAL无法清理。且业务反馈近期无超大事务。

### 根因确认 [T+45m]

在备库上查询逻辑复制应用错误日志和冲突情况。

**确认根因**: E1-RC-05
**证据**: 在备库的`pg_log`目录下，发现逻辑复制worker的日志文件中持续报错："ERROR: duplicate key value violates unique constraint \"uk_order_id\""。确认是应用端在备库手动插入了一条订单数据，而主库随后又通过逻辑复制流发送了同一条记录的插入操作，导致唯一键冲突，逻辑复制回放被阻塞。查询`pg_replication_origin_status`显示该订阅的远程LSN长时间未推进。

### 修复措施

解决逻辑复制冲突，恢复回放，清理积压WAL。

**修复操作**:

- 在备库上，使用gsql连接到订阅数据库，执行`SELECT * FROM pg_replication_origin_status;`确认冲突位置。
- 根据错误信息，在备库上手动删除或修改引起冲突的那条数据（需根据业务逻辑决定）。
- 在备库上，使用`ALTER SUBSCRIPTION sub_app_order DISABLE;`和`ALTER SUBSCRIPTION sub_app_order ENABLE;`重启订阅，或调用系统函数`pg_replication_origin_advance`推进原点LSN（需谨慎）。
- 冲突解决后，观察到备库逻辑复制worker恢复运行，主库`pg_replslot`目录下的旧WAL段文件被自动清理，磁盘使用率下降。
- 建立规范，避免在逻辑复制的目标端直接修改冲突数据，或配置逻辑复制的冲突解决规则。
