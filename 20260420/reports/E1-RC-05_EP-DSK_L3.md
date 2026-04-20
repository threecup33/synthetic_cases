# 逻辑复制冲突致备库回放阻塞，引发主库WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 逻辑复制槽用于跟踪备库已接收但未应用的WAL位置。当备库因逻辑复制冲突（如主备对同一行数据执行了不兼容的DML）而无法应用WAL时，复制槽的restart_lsn将停滞不前，导致主库认为备库未消费WAL，从而在pg_replication_slots视图中观察到逻辑复制槽积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库的WAL应用进程（walreceiver/walwriter）无法推进。主库持续发送WAL，但备库的apply lsn（pg_stat_replication中的flush_lsn）长期不更新，导致sent_lsn与flush_lsn的差值（复制延迟）持续增大。
- **OB-034** → **OB-025**: 在GaussDB主备架构中，主库的WAL日志只有在备库确认应用后（取决于wal_keep_segments和复制槽）才能被回收或归档。由于复制延迟持续升高，备库长期未确认应用，主库必须保留大量未发送/未确认的WAL段文件，导致pg_xlog/pg_wal目录大小异常增长。
- **OB-025** → **OB-027**: pg_database_size函数计算数据库大小时，会包含数据文件、索引以及当前未归档的WAL日志（在GaussDB/openGauss中，WAL目录通常与数据目录在同一挂载点）。WAL目录的异常增长直接贡献于数据库总大小的突增。
- **OB-027** → **OB-024**: 数据库总大小（pg_database_size）的突增，加上可能存在的其他文件（如临时文件、日志文件），导致数据库所在文件系统的已使用空间快速增加，最终触发磁盘使用率超过预设的告警阈值（如85%）。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用`gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"`查询复制状态，发现sent_lsn与flush_lsn差值很小，但flush_lsn与replay_lsn差值巨大。同时，使用`iftop`或`sar -n DEV 1`监控主备间网络流量，发现带宽利用率远未达到上限（例如，千兆网卡仅使用10%）。这表明WAL已成功传输到备库，延迟发生在应用阶段，而非网络传输阶段，因此排除了网络带宽不足的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到92%，超过85%的告警阈值。告警信息包含文件系统挂载点和当前使用量。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先使用 `df -h` 确认磁盘使用率。然后定位到数据库数据目录 `/data/ogdata` 占用最大。使用 `du -sh /data/ogdata/*` 发现 `pg_xlog` 目录异常巨大，超过200GB。随后检查数据库大小和复制状态。

**观察到的现象**: OB-025, OB-027, OB-038

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/ogdata/*
```

```sql
gsql -d postgres -c "SELECT pg_database_size('myapp_db');"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 1. `/data` 分区使用率92%。2. `pg_xlog` 目录占用210GB。3. 业务数据库 `myapp_db` 的 `pg_database_size` 显示为250GB，但实际表数据预估仅40GB。4. 逻辑复制槽 `slot_standby1` 的 `restart_lsn` 在近24小时内未变化。

**考虑的假设**: E1-RC-01, E1-RC-05
**排除的假设**: E1-RC-01 (通过检查网络带宽和复制流状态，发现网络并非瓶颈，延迟在应用层)

### 根因确认 [T+25m]

DBA登录备库（IP: 192.168.1.11）进行检查。查询备库回放进程状态和应用错误日志。

**执行的命令**:

```sql
gsql -d postgres -h 192.168.1.11 -c "SELECT pid, application_name, client_addr, state, sync_state, replay_lag FROM pg_stat_replication WHERE sender_host='192.168.1.10';"
```

```sql
tail -100 /data/ogdata/pg_log/postgresql-2024-*.log | grep -E '(ERROR|FATAL).*replication'
```

```sql
gsql -d postgres -h 192.168.1.11 -c "SELECT * FROM pg_get_replication_slots();"
```

**确认根因**: E1-RC-05
**证据**: 在备库的 `postgresql.log` 中发现持续的错误日志：`ERROR: duplicate key value violates unique constraint "pk_orders"` 和 `CONTEXT: logical replication apply worker for subscription "sub_standby1"`。同时，查询 `pg_stat_replication` 显示备库回放进程状态为 `streaming`，但 `replay_lag` 极大。这确认了逻辑复制订阅 `sub_standby1` 在应用从主库流式传输过来的WAL时，遇到了唯一键冲突（例如，主库INSERT了某行，而备库因之前的手动操作已存在相同主键的行），导致回放进程被阻塞，WAL无法继续应用。此冲突未被自动处理或人工干预，致使复制槽积压，连锁引发主库WAL保留和磁盘空间问题。

### 修复措施

解决逻辑复制冲突并清理积压的WAL。

**修复操作**:

- 1. 在备库上，暂停逻辑复制订阅：`gsql -d myapp_db -h 192.168.1.11 -c "ALTER SUBSCRIPTION sub_standby1 DISABLE;"`。
- 2. 根据错误日志定位冲突数据行，在备库上手动协调数据（例如，删除备库上的冲突行或更新为主库的值）。
- 3. 重新启用订阅：`gsql -d myapp_db -h 192.168.1.11 -c "ALTER SUBSCRIPTION sub_standby1 ENABLE;"`。
- 4. 观察备库回放进程恢复，确认 `pg_replication_slots` 中的 `restart_lsn` 开始推进。
- 5. 在主库上，确认WAL开始被正常清理：`gsql -d postgres -c "SELECT pg_switch_xlog();"` 并观察 `pg_xlog` 目录大小下降。
- 6. 设置磁盘空间监控，并考虑配置逻辑复制冲突处理策略（如`conflict_resolution`参数）或加强变更管理流程。
