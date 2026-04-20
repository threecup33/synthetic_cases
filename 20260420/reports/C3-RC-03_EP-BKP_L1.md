# 因表膨胀导致磁盘满，进而引发物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_analyze_scale_factor` = `0.1`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-03** → **OB-024**: 由于autovacuum配置不当，核心业务表及其索引上的死元组未被及时清理，导致表和索引物理文件持续膨胀，占用了大量磁盘空间，使得数据目录所在磁盘分区使用率快速上升并超过90%的告警阈值。
- **OB-024** → **OB-050**: 当磁盘使用率超过95%时，数据库实例仍可运行，但备份进程（gs_basebackup）在尝试创建备份文件时，因目标路径（与数据目录同盘）剩余空间不足，无法写入完整的备份数据，导致进程异常退出并返回非0错误码。

## 诊断过程

### 告警触发 [T+0m]

夜间例行物理备份任务失败告警。监控系统显示备份脚本返回错误码 1，日志提示 'could not write to file' 和 'No space left on device'。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主节点，首先检查备份目标路径（/gaussdb/backup）的磁盘空间，发现该路径与数据目录（/gaussdb/data）同属一个逻辑卷，整体磁盘使用率已达96%。

**观察到的现象**: OB-024

**执行的命令**:

```sql
df -h /gaussdb
```

```sql
ls -lh /gaussdb/backup/ | tail -5
```

**关键发现**: 磁盘根分区使用率96%，备份目录下最新的备份文件大小异常，仅为几十MB，远小于正常TB级别。

**考虑的假设**: C3-RC-04, C3-RC-05, C3-RC-03
**排除的假设**: C3-RC-04（备份文件未定期清理）：检查备份策略，旧备份已按策略被清理，目录中无冗余文件。, C3-RC-05（日志文件无限增长）：检查pg_log和gs_profile目录，日志已按配置轮转，大小正常。

### 根因确认 [T+25m]

聚焦于数据目录本身的空间占用。使用gsql连接数据库，查询数据库总体大小及表空间使用明细，发现单个业务数据库尺寸异常巨大，且近一周增长迅猛。进一步分析该库内的大表。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -d myappdb -c "SELECT schemaname, tablename, pg_relation_size('"' || schemaname || '"."' || tablename || '"') as table_size, pg_total_relation_size('"' || schemaname || '"."' || tablename || '"') as total_size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY total_size DESC LIMIT 10;"
```

```sql
gsql -d myappdb -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_all_tables WHERE n_dead_tup > 10000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

**确认根因**: C3-RC-03
**证据**: 发现核心交易表 `t_order` 的 `n_dead_tup` 高达数千万行，`last_autovacuum` 时间为一周前。其表大小（pg_relation_size）与总大小（含索引，pg_total_relation_size）几乎相同，表明索引膨胀不严重，但表本身因死元组堆积已极度膨胀。计算得出该表的死元组比例超过40%。由于 `autovacuum_vacuum_scale_factor` 设置为0.2，该表需要积累超过20%的死元组才会触发自动清理，在高并发UPDATE/DELETE场景下，清理速度跟不上产生速度，导致死元组和物理空间持续累积。

### 修复措施

立即清理磁盘空间以恢复备份，并调整维护策略防止复发。

**修复操作**:

- 1. 紧急清理：在业务低峰期，对 `t_order` 表执行手动VACUUM FULL（需锁表，已申请窗口）。命令：`gsql -d myappdb -c "VACUUM FULL VERBOSE t_order;"`
- 2. 参数调优：针对该大表降低自动清理阈值，并提高清理成本限制。命令：`gsql -d myappdb -c "ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_cost_limit = 2000);"`
- 3. 空间监控：将数据库文件系统使用率纳入核心监控项，设置高于85%的预警。
- 4. 备份恢复：清理后磁盘空间释放至70%，重新执行备份任务成功。
