# 核心业务表膨胀致数据盘写满引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于核心业务表存在高频的UPDATE/DELETE操作，且autovacuum配置保守，清理速度跟不上，导致死元组堆积，表和索引物理文件持续膨胀，使得数据库整体占用空间快速增长。
- **OB-027** → **OB-024**: 数据库文件（包括膨胀的表和索引）的持续增长，直接占用了数据盘的大量空间，导致磁盘使用率在短时间内超过预设的90%告警阈值。
- **OB-024** → **OB-041**: 当数据盘使用率达到100%时，数据库进程无法写入新的数据页或WAL日志，导致主DN进程因I/O错误而异常退出。集群管理器（CM）检测到主DN下线，但由于备DN同步状态或资源问题未能成功接管，最终整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为“不可用”。通过gs_ctl query查看集群状态失败，应用端报告所有数据库连接均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录主机，首先检查集群管理状态。发现主DN进程已不存在，尝试启动失败。检查操作系统日志（/var/log/messages）发现主DN数据目录所在磁盘的I/O错误记录。随后检查磁盘空间。

**观察到的现象**: OB-024, OB-056

**执行的命令**:

```sql
cm_ctl query
```

```sql
ps -ef | grep gaussdb
```

```sql
df -h /gaussdb
```

```sql
tail -100 /var/log/messages
```

**关键发现**: 1. cm_ctl显示集群状态为“Unavailable”。2. 主DN进程已退出。3. 数据盘 `/dev/sdb` 挂载在 `/gaussdb`，使用率为100%。4. 系统日志显示数据库进程因“No space left on device”错误而终止。

**考虑的假设**: C3-RC-05, C3-RC-01
**排除的假设**: C3-RC-05 (日志文件无限增长)：检查pg_log目录大小，仅占用了几个GB，并非主要空间占用者。, C3-RC-01 (归档阻塞致WAL无法释放)：检查pg_xlog目录，WAL文件数量正常，未发现异常积压。archive_command配置正确且历史执行成功。

### 根因确认 [T+25m]

清理部分临时文件释放少量空间后，紧急启动主DN。连接数据库，分析空间占用的具体来源。发现单个业务数据库尺寸异常巨大，进一步定位到几张核心交易表。

**执行的命令**:

```sql
rm /gaussdb/data/dn1/pg_location/*.tmp
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -M primary
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d mydb -c "SELECT schemaname, tablename, pg_relation_size('"' || schemaname || '"."' || tablename || '"') as size, n_dead_tup, n_live_tup FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY size DESC LIMIT 5;"
```

```sql
gsql -d mydb -c "\d+ core_transaction_202405"
```

**确认根因**: C3-RC-03
**证据**: 1. 数据库`mydb`尺寸接近1TB，占用了总空间的85%。2. 表`core_transaction_202405`单表大小超过600GB，且`n_dead_tup`（死元组数量）高达数千万，与`n_live_tup`（活元组）比例超过10:1，表明该表存在严重膨胀。3. 该表索引的总大小也超过200GB。结合业务了解，该表每日有数亿次的UPDATE操作，autovacuum清理速度远低于死元组产生速度，导致物理文件不断膨胀，最终写满磁盘。

### 修复措施

紧急扩容磁盘，并对膨胀最严重的表进行清理和重建，优化autovacuum配置。

**修复操作**:

- 联系基础设施团队，对`/gaussdb`数据盘进行在线扩容。
- 在业务低峰期，对`core_transaction_202405`表执行`VACUUM FULL`（或使用`CREATE TABLE...AS SELECT`重建）以回收空间。
- 对相关索引执行`REINDEX`。
- 调整该表的autovacuum参数，降低`autovacuum_vacuum_scale_factor`并提高`autovacuum_vacuum_cost_limit`，加速清理。
- 建立定期监控，跟踪关键表的死元组比例和物理大小。
