# XID wraparound未处理导致DN崩溃及数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `autovacuum_freeze_max_age` = `2000000000`
  - `vacuum_freeze_table_age` = `1500000000`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于未及时执行vacuum freeze，数据库中最老的事务ID（XID）持续增长，导致XID age接近或超过20亿的wraparound危险阈值。
- **OB-049** → **OB-056**: 当XID age达到wraparound危险阈值时，数据库会进入紧急模式，强制中断所有新事务，并启动一个单事务的autovacuum来执行freeze操作。如果此过程中数据库进程因资源争抢或内部错误（如尝试访问已损坏的事务元数据页）而崩溃，将导致DN进程异常退出。
- **OB-056** → **OB-048**: DN进程在异常退出或重启过程中，如果发生不干净的关闭（如kill -9），可能导致正在写入的数据页不完整。当备库尝试回放WAL或主库重启后读取这些不完整的数据页时，会触发checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，集群中一个DN节点（dn_6001）的日志中频繁出现"invalid page in block xxx of relation base/xxx/xxx"错误，表明数据页checksum校验失败。同时，该DN进程状态不稳定，间歇性重启。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA登录到问题DN所在主机，检查gaussdb日志（$GAUSSLOG/pg_log/dn_6001/）。发现日志中除了checksum错误，还在更早的时间点记录了"database is not accepting commands to avoid wraparound data loss in database"的警告。随后使用gsql连接到该DN，查询事务年龄。

**观察到的现象**: OB-049

**执行的命令**:

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-2024-*.log | grep -E '(invalid page|wraparound|PANIC)'
```

```sql
gsql -p 40000 -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_catalog.pg_database ORDER BY 2 DESC;"
```

```sql
gsql -p 40000 -d postgres -c "SELECT schemaname, relname, age(relfrozenxid) FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON c.relnamespace = n.oid WHERE c.relkind IN ('r', 't') ORDER BY age(relfrozenxid) DESC LIMIT 10;"
```

**关键发现**: 1. 日志显示在checksum错误前，数据库曾因接近事务回卷（wraparound）危险阈值而进入只读模式。2. 查询显示数据库`mydb`的`age(datfrozenxid)`高达1.9亿，且部分大表的`age(relfrozenxid)`已超过1.5亿的`vacuum_freeze_table_age`阈值。3. 检查autovacuum进程状态，发现针对这些老表的autovacuum freeze作业曾启动但未成功完成。

**考虑的假设**: D2-RC-01, D2-RC-03
**排除的假设**: D2-RC-01: 硬件故障致数据页损坏。排查了存储SMART信息、RAID状态及操作系统dmesg日志，未发现磁盘硬件错误或坏道报告。同时，checksum失败集中在特定表的特定数据页，而非随机分布，不符合典型硬件故障特征。

### 根因确认 [T+30m]

结合事务年龄极高和autovacuum freeze未完成的证据，深入分析在wraparound紧急模式下的进程行为。检查了在告警时间点前后的详细日志和进程状态。

**确认根因**: D2-RC-03
**证据**: 1. 在`postgresql.conf`中，`autovacuum_freeze_max_age`设置为默认的20亿。查询`pg_catalog.pg_database`显示`mydb`的`datfrozenxid`年龄已超过19亿，触发了wraparound保护机制。2. 日志序列显示：数据库进入紧急模式，启动强制autovacuum freeze -> freeze进程在扫描某大表的老版本行时消耗大量内存和IO -> 系统负载高导致进程响应变慢 -> 最终该DN的gaussdb进程因内部错误（可能与清理过程中访问到复杂的事务状态有关）而`PANIC`退出（OB-056）。3. 进程异常退出后，部分未完全落盘或正在写入的页面损坏，导致后续重启时读取这些页面触发checksum错误（OB-048）。根本原因是长期未监控和处理事务年龄，导致系统在临界点被迫执行高负载的freeze操作时发生连锁故障。

### 修复措施

在维护窗口，分步骤解决wraparound问题并修复损坏数据。

**修复操作**:

- 1. 使用`cm_ctl`将问题DN切换为备机，隔离故障影响。
- 2. 在备机模式下，以单用户模式启动该DN：`gs_ctl start -D /data/dn_6001 -M standby -o '-b single'`。
- 3. 连接到单用户模式实例，对年龄最大的表手动执行低优先级VACUUM FREEZE：`VACUUM (FREEZE, VERBOSE, DISABLE_PAGE_SKIPPING) my_schema.my_large_table;`。
- 4. 逐步处理完所有老表后，关闭实例并以正常模式重启备机。
- 5. 主备重建同步后，修改集群配置：适度调低`autovacuum_freeze_max_age`（如至18亿）和`vacuum_freeze_table_age`（如至14亿），并增加监控对`age(datfrozenxid)`的告警。
- 6. 对于checksum失败的页面，在确认备机数据已同步且完整后，通过`gs_ctl build`重建该DN数据目录，从其他健康副本恢复数据。
