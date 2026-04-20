# 应用缓存掩盖写入压力致XID耗尽，紧急VACUUM引发数据页损坏

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `autovacuum_freeze_max_age` = `2000000000`
  - `wal_level` = `hot_standby`
  - `data_checksums` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-04** → **OB-049**: 应用层缓存未失效，导致大量读请求被缓存命中，数据库写入压力被掩盖，长时间未触发VACUUM FREEZE操作，事务ID（XID）持续消耗，使得XID age不断累积并接近wraparound危险阈值。
- **OB-049** → **OB-048**: 当XID age接近wraparound阈值时，数据库进入紧急模式，强制进行全库范围的VACUUM FREEZE。此操作会大量修改数据页，生成大量WAL日志。在高并发写入场景下，WAL写入压力剧增，可能因I/O子系统瞬时过载或软件bug，导致部分数据页在写入磁盘时发生静默损坏，后续读取时触发checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

数据库监控系统告警，显示主库（Primary）出现数据页checksum校验失败错误，相关业务查询返回错误。告警信息来自数据库日志（pg_log/）中的错误条目。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录主库，首先检查数据库日志确认错误详情。随后检查数据库整体状态，并排查可能导致数据损坏的常见原因，如存储硬件故障、内存错误或主备复制异常。

**观察到的现象**: OB-049

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 1. 发现数据库的XID age（`age(datfrozenxid)`）已接近19亿，非常接近参数`autovacuum_freeze_max_age`（20亿）设置的阈值。2. `pg_stat_all_tables`显示多个大表的`last_autovacuum`时间远在数天之前，但`n_dead_tup`并不高。3. 主备复制状态正常，无延迟。4. 集群状态正常，无节点下线。

**考虑的假设**: D2-RC-01, D2-RC-04, E1-RC-03
**排除的假设**: D2-RC-01（硬件故障）：存储阵列SMART状态正常，未报告坏道。, D2-RC-04（静默错误）：近期未进行存储迁移或底层变更，且仅在此次紧急VACUUM后出现checksum错误，指向特定操作关联。, E1-RC-03（大事务致WAL突增）：检查`pg_stat_activity`未发现运行时间极长的事务，且WAL目录大小增长平稳，非单一事务导致。

### 根因确认 [T+60m]

深入分析XID age异常增长的原因。通常XID快速消耗源于高写入负载。但查询`dbe_perf.statement`历史视图和操作系统监控，发现数据库实例本身的TPS（每秒事务数）和IOPS并不高，与应用报告的业务量不符。与应用团队沟通后发现，该业务系统使用了激进的应用层缓存（如Redis），缓存命中率高达99%。近期缓存集群曾发生短暂故障后恢复，但缓存失效策略配置为较长的TTL，导致故障期间及恢复后一段时间内，大量本应直达数据库的读请求仍被旧缓存响应，数据库真实的写入负载（消耗XID）被持续掩盖，未能引起运维关注并提前干预。直到XID age触发阈值，数据库强制进行全库VACUUM FREEZE，该操作产生巨大I/O压力，在某个瞬间导致了数据页写入不完整，引发checksum错误。

**确认根因**: D1-RC-04
**证据**: 1. 数据库监控显示的低TPS与业务方报告的高业务量存在矛盾。2. 应用架构文档确认使用了读写分离且读流量有高缓存命中率。3. 应用日志显示在缓存集群异常期间，数据库读请求未出现预期增长。4. 数据库checksum错误的时间点与`pg_stat_activity`中出现的强制VACUUM进程时间点完全吻合。

### 修复措施

1. 短期：对checksum失败的数据页，尝试使用备份进行恢复。若影响范围小，可考虑使用`gs_dump`导出健康数据后重建表。2. 中期：调整应用缓存失效策略，缩短TTL，并建立缓存穿透时的数据库负载监控告警。在数据库层面，适当调低`autovacuum_freeze_max_age`参数，并增加对`age(datfrozenxid)`的监控告警。3. 长期：推动应用架构优化，引入缓存双写、延迟失效等更健壮的缓存策略，并定期进行数据库健康检查（包括XID age）。

**修复操作**:

- 使用gs_basebackup从健康的备库重建损坏的主库数据目录（在维护窗口进行）。
- 协调应用团队优化缓存配置，设置更短的缓存失效时间。
- 在数据库监控平台新增对`max(age(datfrozenxid))`的告警，阈值设为15亿。
