# 核心业务表膨胀致磁盘满，引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `data_directory` = `/gaussdb/data/dn1`
  - `wal_level` = `hot_standby`
  - `max_connections` = `1000`
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-03** → **OB-024**: 核心业务表因频繁的UPDATE/DELETE操作产生大量死元组，且autovacuum清理不及时，导致表和索引物理文件持续膨胀，占用大量磁盘空间，使得数据目录所在分区的使用率快速上升并超过告警阈值（如90%）。
- **OB-024** → **OB-034**: 主库数据目录磁盘空间不足，导致WAL日志写入和切换变慢，WAL sender进程向备库发送WAL日志的速率下降。同时，备库在应用WAL进行回放时，也可能因为本地磁盘I/O性能下降（由于空间紧张导致文件系统碎片化或元数据操作变慢）而变慢，最终表现为主备复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境主备集群的复制延迟持续升高，从正常的毫秒级增长到超过5分钟，且延迟趋势未见缓解。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制状态和网络。使用gsql连接数据库，查询复制流状态和备库回放位置。发现WAL sender进程状态正常，但sent_lsn和flush_lsn的差距在拉大。初步怀疑是备库回放慢或网络带宽问题。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
ping -c 5 <standby_ip>
```

```sql
ss -tinp | grep :5432
```

**关键发现**: 网络连通性和带宽正常，备库连接状态为'streaming'，但replay_location明显落后于sent_location。在备库执行`gs_ctl query -D /gaussdb/data/dn1`确认回放延迟。同时注意到主库的磁盘空间监控也刚触发告警。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-06
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：网络测试（ping, ss）显示RTT正常，无丢包，带宽监控也未显示饱和，排除网络问题。, E1-RC-02 (备库I/O能力不足)：检查备库节点系统监控，其磁盘I/O使用率和await值均处于正常水平，未发现性能瓶颈。, C3-RC-06 (主备复制延迟致主库保留WAL无法回收)：查询`pg_stat_archiver`和WAL目录，发现归档正常，未积压。且`pg_current_xlog_location`与`pg_stat_get_wal_senders().sent_location`差距不大，说明主库WAL生成和发送未因保留策略而阻塞，此RC是延迟的结果而非原因。

### 根因确认 [T+25m]

将排查重点转向主库自身状态。发现数据目录磁盘使用率已达95%。进一步分析是哪些对象占用了大量空间。

**确认根因**: C3-RC-03
**证据**: 1. 执行 `df -h /gaussdb/data` 确认数据目录所在分区使用率为95%。
2. 使用 `gsql -d postgres -c \"SELECT schemaname, tablename, pg_table_size(oid) as table_size, pg_indexes_size(oid) as index_size, pg_total_relation_size(oid) as total_size FROM pg_catalog.pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY total_size DESC LIMIT 10;\"` 发现核心业务表 `user_orders` 及其索引总大小异常巨大，远超预期。
3. 查询该表的膨胀情况：`gsql -d postgres -c \"SELECT n_live_tup, n_dead_tup, last_vacuum, last_autovacuum FROM dbe_perf.stat_user_tables WHERE relname = 'user_orders';\"` 结果显示 `n_dead_tup` 数量高达数千万，`last_autovacuum` 是几小时前，但死元组比例仍超过50%，说明autovacuum清理速度跟不上业务UPDATE/DELETE产生死元组的速度，导致表和索引严重膨胀，持续占用磁盘空间。

### 修复措施

紧急清理磁盘空间并处理表膨胀问题。

**修复操作**:

- 1. 立即在业务低峰期，对 `user_orders` 表执行手动VACUUM FULL以回收空间：`gsql -d postgres -c \"VACUUM FULL VERBOSE ANALYZE user_orders;\"`。操作后表大小显著缩小。
- 2. 调整该表的autovacuum相关参数，降低触发阈值，加快清理频率：`gsql -d postgres -c \"ALTER TABLE user_orders SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_limit = 2000);\"`。
- 3. 监控磁盘使用率下降至安全水平（70%以下）。
- 4. 观察主备复制延迟，随着主库磁盘I/O压力缓解，WAL发送和备库回放速度恢复正常，延迟逐渐消除。
- 5. 建立定期巡检机制，监控核心表的死元组比例和物理大小。
