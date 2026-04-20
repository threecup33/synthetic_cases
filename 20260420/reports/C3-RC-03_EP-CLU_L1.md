# 核心业务表膨胀致磁盘写满引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-03** → **OB-024**: 核心业务表因频繁的UPDATE/DELETE操作产生大量死元组，且autovacuum清理不及时，导致表和索引物理文件持续膨胀，占用了大量磁盘空间。
- **OB-024** → **OB-041**: 数据目录所在磁盘使用率达到100%，数据库进程无法写入新的WAL日志或数据文件，导致主DN进程因I/O错误而异常退出。集群管理器（CM）检测到主DN下线后，尝试启动备DN接管失败，最终整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库集群状态为不可用。应用侧反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录管理节点，使用cm_ctl检查集群状态，确认主DN进程已消失，备DN处于Standby状态但未接管。尝试手动启动主DN失败。检查操作系统日志（/var/log/messages）发现数据库数据目录所在磁盘的I/O错误记录。

**观察到的现象**: OB-024, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
df -h /gaussdb
```

```sql
tail -100 /var/log/messages | grep -i 'gaussdb\|I/O error'
```

**关键发现**: 集群状态为不可用（Unavailable）。数据目录挂载点 `/gaussdb` 使用率为100%。系统日志显示数据库进程因‘No space left on device’错误而终止。

**考虑的假设**: C3-RC-05, C3-RC-01
**排除的假设**: C3-RC-05 (日志文件无限增长)：检查pg_log目录大小正常，未发现异常增长的日志文件。, C3-RC-01 (归档阻塞)：检查WAL归档状态和archive_command，命令执行正常，未发现阻塞。

### 根因确认 [T+20m]

清理部分临时文件释放少量空间后，紧急启动主DN。登录数据库，检查数据库和表空间大小，发现核心业务表`orders`的物理大小异常巨大。进一步分析该表的膨胀情况。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_database_size('业务库名');"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename) as size, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE tablename = 'orders';"
```

```sql
gsql -d 业务库名 -c "SELECT schemaname, tablename, pg_relation_size(schemaname||'.'||tablename) as total_size, pg_relation_size(schemaname||'.'||tablename, 'main') as table_size, pg_relation_size(schemaname||'.'||tablename, 'fsm') as fsm_size, pg_relation_size(schemaname||'.'||tablename, 'vm') as vm_size FROM pg_relation_size('public.orders');"
```

**确认根因**: C3-RC-03
**证据**: 表`orders`的物理大小（pg_relation_size）高达800GB，但根据业务数据量估算其有效数据仅约200GB。pg_stat_user_tables显示该表的`n_dead_tup`（死元组数）超过1亿，且`last_autovacuum`时间远在一天以前，表明autovacuum未能及时清理死元组，导致表和索引文件严重膨胀，是占用磁盘空间的主要因素。

### 修复措施

紧急扩容磁盘空间。在业务低峰期，对膨胀严重的`orders`表执行VACUUM FULL操作以回收空间。优化autovacuum相关参数（降低autovacuum_vacuum_scale_factor，增加autovacuum_max_workers），并建立定期监控表膨胀的机制。

**修复操作**:

- 1. 联系基础设施团队紧急对`/gaussdb`目录进行磁盘扩容。
- 2. 在维护窗口执行：`gsql -d 业务库名 -c "VACUUM FULL VERBOSE ANALYZE public.orders;"`。
- 3. 调整postgresql.conf: `autovacuum_vacuum_scale_factor = 0.05`, `autovacuum_max_workers = 4`，并重启生效。
- 4. 部署定时任务，每周查询`pg_stat_user_tables`中`n_dead_tup`高且长时间未vacuum的表。
