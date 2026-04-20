# 主备集群因XID接近回卷触发紧急模式，导致数据页checksum校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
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
  - `autovacuum` = `off`
  - `vacuum_freeze_min_age` = `50000000`
  - `vacuum_freeze_table_age` = `1500000000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于autovacuum进程被错误配置为不清理事务ID，导致数据库中最早的事务ID（oldestXid）持续增长，接近理论最大值（2^31），触发了XID wraparound的预警机制。
- **OB-049** → **OB-048**: 当XID age超过20亿（2^31）时，数据库为防止事务ID回卷（wraparound）灾难，会强制进入单用户模式并启动紧急清理。在此过程中，数据库可能尝试对某些包含旧事务ID的数据页进行特殊处理或标记，若系统在高压下或存在存储子系统不稳定，可能导致数据页在内存中被异常修改后写回磁盘，从而破坏了原有的checksum值。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警，显示主数据库节点（Primary DN）日志中出现大量"invalid page in block"错误，提示数据页checksum校验失败。同时，应用端报告部分查询返回错误"could not read block XXX of relation YYY: read only 0 of 8192 bytes"。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录主节点，首先检查集群状态和磁盘健康，排除硬件故障。然后检查数据库日志，发现checksum错误前，有关于"database must be vacuumed within XXX transactions"的警告。

**观察到的现象**: OB-049

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_database WHERE datname = 'myapp';"
```

```sql
gsql -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY age(datfrozenxid) DESC;"
```

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 1000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: 1. 集群状态正常，CM未报告DN下线。2. 关键发现：数据库`myapp`的`age(datfrozenxid)`值高达1.99亿，已非常接近wraparound危险阈值（通常为2亿）。3. `autovacuum`参数被设置为`off`。4. 多个核心业务表的`last_autovacuum`时间为数周前，且死元组数量巨大。

**考虑的假设**: D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-01 (硬件故障致数据页损坏)：使用`gs_check`工具检查磁盘SMART状态和文件系统，未发现硬件错误。备库相同数据页checksum正常，排除了普遍性硬件损坏。, D2-RC-04 (存储层静默错误)：对比主备库同一数据文件的内容（使用`gs_checksum`工具），发现只有主库特定页checksum错误，且这些页的修改时间与数据库进入紧急模式警告的时间吻合，指向数据库自身行为导致，而非底层静默错误。

### 根因确认 [T+45m]

结合警告日志和查询结果，确认根因是XID age接近回卷阈值，且由于autovacuum被关闭，系统未能自动进行预防性freeze操作。数据库在尝试防止wraparound灾难的紧急处理过程中，异常写入了损坏的页。

**确认根因**: D2-RC-03
**证据**: 1. 数据库日志序列：先出现"warning: database \"myapp\" must be vacuumed within 1000000 transactions"，随后出现"PANIC: could not access status of transaction XXX"和checksum错误。2. SQL查询证实`age(datfrozenxid) > 190000000`且`autovacuum=off`。3. 错误的数据页内容分析显示其包含异常的事务ID标记，与wraparound处理逻辑相符。

### 修复措施

1. 立即启用单用户模式，对问题数据库执行紧急VACUUM FREEZE。2. 修复后，修改数据库参数，重新开启并合理配置autovacuum。3. 对checksum失败的表使用`gs_dump`导出、`DROP TABLE`、`gs_restore`的方式重建。4. 建立XID age监控告警，阈值设置为1.5亿。

**修复操作**:

- gsql -d postgres -c "ALTER SYSTEM SET autovacuum = on;"
- gsql --single-transaction -d myapp -c "VACUUM FREEZE;"
- gs_dump -t public.broken_table myapp > /tmp/backup.sql
- gsql -d myapp -c "DROP TABLE public.broken_table;"
- gsql -d myapp -f /tmp/backup.sql
- 配置监控脚本定期执行：gsql -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_database WHERE age(datfrozenxid) > 150000000;"
