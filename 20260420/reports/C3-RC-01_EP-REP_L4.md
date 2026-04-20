# 归档失败与autovacuum阻塞共同导致磁盘满及主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令配置的目标存储空间已满，导致归档进程执行失败，无法将已切换的WAL文件归档并删除。
- **OB-037** → **OB-025**: 归档失败导致主库无法回收旧的WAL文件，pg_xlog/pg_wal目录下的WAL文件持续堆积，目录大小快速增长。
- **OB-025** → **OB-024**: WAL目录占用大量磁盘空间，导致数据库所在分区的磁盘使用率超过告警阈值（如90%）。
- **B1-RC-06** → **OB-007**: 业务存在大量UPDATE/DELETE操作，且autovacuum清理速度慢，导致表的死元组比例超过设定的阈值（如20%）。
- **OB-007** → **OB-009**: 高死元组比例触发autovacuum进程对表进行清理，但清理过程需要获取AccessExclusiveLock，与业务长事务或DDL操作产生锁等待。
- **OB-009** → **OB-027**: autovacuum进程被阻塞，无法有效清理死元组，导致表空间无法释放，pg_database_size持续增长，进一步消耗磁盘空间。
- **OB-024** → **OB-034**: 磁盘空间不足导致主库无法写入新的WAL日志，WAL发送进程（WAL sender）阻塞，备库无法接收新的WAL日志进行回放，复制延迟持续升高。
- **OB-027** → **OB-024**: 数据库数据文件（表/索引）的持续增长，进一步加剧了磁盘使用率的上升。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: 通过 `gsql -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = 'mydb';"` 查询，发现temp_files和temp_bytes指标正常，且检查 `$GAUSSLOG/pg_log/` 和 `$GAUSSDATA/base/pgsql_tmp` 目录大小无异常增长，排除了临时文件堆积导致磁盘满的可能。

### 假设 2: C3-RC-03 — 表/索引膨胀致空间持续增长

- 支持该假设的 OB: OB-024, OB-027
- 排除证据: 虽然观察到pg_database_size增长，但通过 `gsql -c "SELECT schemaname, tablename, n_dead_tup, n_live_tup, round(n_dead_tup::numeric/(n_dead_tup+n_live_tup),2) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"` 发现主要问题是死元组比例高，而非索引膨胀。进一步使用 `gsql -c "SELECT schemaname||'.'||tablename as table_name, pg_relation_size(oid) as table_size, pg_indexes_size(oid) as index_size FROM pg_class WHERE relkind='r' ORDER BY pg_relation_size(oid) DESC LIMIT 5;"` 检查，确认表与索引大小比例正常，无显著膨胀。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主备复制延迟持续升高，延迟从几分钟增长到超过1小时。同时收到磁盘使用率超过90%的告警。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+10m]

首先检查主备复制状态。登录主库，使用gsql检查WAL发送进程和备库回放位点。发现sent_lsn与replay_lsn差距巨大。检查磁盘空间，发现pg_xlog目录异常大。初步怀疑是WAL堆积导致磁盘满，进而影响复制。

**观察到的现象**: OB-034, OB-025, OB-024

**执行的命令**:

```sql
gsql -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog/* | sort -rh | head -10
```

**关键发现**: sent_lsn远超前于replay_lsn。pg_xlog目录占用超过200GB，占用了数据盘绝大部分空间。磁盘使用率已达95%。

**考虑的假设**: C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-02 — 检查临时文件指标和目录，未发现异常。, C3-RC-03 — 检查表和索引大小及死元组，发现死元组问题突出，但非典型膨胀。

### 排查过程 [T+30m]

深入调查WAL堆积原因。检查归档状态和配置。同时，注意到数据库整体大小也在增长，怀疑有业务表膨胀。检查autovacuum状态和锁信息。

**观察到的现象**: OB-037, OB-027, OB-009, OB-007

**执行的命令**:

```sql
gsql -c "SELECT * FROM pg_stat_archiver;"
```

```sql
ls -lh /archive/
```

```sql
gsql -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -c "SELECT relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE mode LIKE '%Exclusive%' AND granted = false;"
```

```sql
gsql -c "SELECT schemaname, relname, last_autovacuum, n_dead_tup FROM pg_stat_user_tables WHERE n_dead_tup > 10000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: pg_stat_archiver显示last_failed_wal和last_failed_time有值，归档失败。归档目录`/archive`所在分区已满。pg_database_size相比上周增长30%。发现多个autovacuum进程在等待AccessExclusiveLock，被一个运行了数小时的长查询阻塞。多个核心业务表的死元组比例超过40%。

**考虑的假设**: C3-RC-01, B1-RC-06

### 根因确认 [T+60m]

综合所有证据，确认根因。归档失败是直接触发点，但autovacuum阻塞导致的表空间无法回收加剧了磁盘消耗，两者共同作用导致磁盘快速写满。磁盘满最终阻塞了WAL写入和发送，引起主备延迟。

**确认根因**: C3-RC-01, B1-RC-06
**证据**: 1. `pg_stat_archiver` 显示归档命令持续失败，原因为`/archive`磁盘空间100%已满。2. 长事务（`pg_stat_activity`中可见）持有锁，阻塞了多个试图清理高死元组表的autovacuum进程（`pg_locks`和`pg_stat_user_tables`证实）。3. `du`命令显示pg_xlog目录巨大，且最早的WAL文件时间远早于`wal_keep_segments`应保留的范围，证明因归档失败而无法删除。

### 修复措施

采取紧急措施释放磁盘空间并恢复复制，随后进行根本性修复。

**修复操作**:

- 1. 紧急清理归档目录`/archive`下的过期备份文件，释放空间。
- 2. 手动执行 `gsql -c 'SELECT pg_switch_wal();'` 并观察归档进程恢复，确认旧的WAL文件开始被归档删除。
- 3. 与业务方协调，终止阻塞autovacuum的长查询事务。
- 4. 对死元组比例极高的核心表，在业务低峰期手动执行 `VACUUM FULL`。
- 5. 优化归档策略，将归档目录迁移至更大容量的存储，并设置监控告警。
- 6. 审查并优化autovacuum相关参数（如autovacuum_vacuum_cost_delay, autovacuum_max_workers），并考虑对核心表设置更激进的vacuum阈值。
