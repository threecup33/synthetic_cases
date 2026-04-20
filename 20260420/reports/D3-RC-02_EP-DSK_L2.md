# 物化视图误删引发查询风暴与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `max_connections` = `1000`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-02** → **OB-005**: 一个关键的物化视图（MATERIALIZED VIEW）被意外删除，导致依赖该视图的批量报表查询在解析阶段因找不到对象而失败。应用层未处理此错误，而是不断重试发起新的连接和查询，每个查询都在尝试解析不存在的对象，导致大量会话长时间处于‘running’状态，等待解析完成或超时。
- **OB-005** → **OB-027**: 大量长时间运行的失败查询会话持续占用连接，每个会话都会分配一定的后端进程内存和元数据缓存。由于查询不断失败重试，产生了大量的事务日志（WAL）用于记录这些失败的事务状态。同时，系统表（如pg_class, pg_depend）中关于该被删除视图的无效依赖条目未被及时清理，导致数据库目录（catalog）的物理大小在失败事务的反复冲击下异常增长，表现为pg_database_size()查询结果持续快速上升。
- **OB-027** → **OB-024**: 数据库目录（catalog）数据文件和WAL日志文件的异常快速增长，迅速消耗了为数据目录预留的磁盘分区空间。由于主库需要为所有失败的事务生成WAL，且WAL归档可能因空间问题变慢，导致WAL堆积，进一步加剧磁盘使用率，最终触发磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在磁盘分区使用率超过90%阈值。告警信息显示数据目录（/gaussdb/data/dn1）空间增长迅猛。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库，首先检查数据库总体大小和表空间使用情况，发现数据库总大小异常增长。随后检查当前活动会话，发现大量会话处于‘active’状态且运行时间极长，但执行的SQL文本看起来是简单的报表查询。尝试分析其中一个会话，发现其状态异常。

**观察到的现象**: OB-027, OB-005

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_database_size('myapp_db');"
```

```sql
gsql -d myapp_db -c "SELECT datname, pid, state, query, now() - xact_start AS duration FROM dbe_perf.session WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d myapp_db -c "SELECT pg_sleep(1);" -- 在另一个会话中执行，测试连接和简单查询是否正常
```

**关键发现**: 1. 数据目录分区使用率已达95%。2. 数据库`myapp_db`的大小在过去一小时内增长了约30GB，远超正常业务增量。3. `dbe_perf.session`视图显示有超过50个会话，其`state`为‘active’，`query`字段显示为类似`SELECT * FROM mv_sales_daily_summary WHERE ...`的语句，且`duration`（持续时间）都超过了300秒。4. 手动执行简单查询`SELECT pg_sleep(1);`可以快速返回，说明数据库服务基本正常，但特定查询卡住。

**考虑的假设**: C3-RC-03, B4-RC-02
**排除的假设**: C3-RC-03 (表/索引膨胀致空间持续增长)：使用`gsql -d myapp_db -c \"SELECT schemaname, relname, pg_size_pretty(pg_relation_size(relid)) FROM pg_catalog.pg_statio_user_tables ORDER BY pg_relation_size(relid) DESC LIMIT 5;\"`检查，发现用户表大小稳定，没有单表异常膨胀。, B4-RC-02 (大量慢查询长期占用线程)：虽然现象符合，但通常慢查询不会导致数据库总大小（pg_database_size）在短时间内暴增。需要探究这些‘慢查询’的本质。

### 根因确认 [T+25m]

为了探究这些长运行查询的具体状态，DBA使用系统函数查看其中一个会话的等待事件和更详细的状态。同时，尝试直接执行一个卡住的查询语句，并检查相关对象是否存在。

**确认根因**: D3-RC-02
**证据**: 1. 执行`gsql -d myapp_db -c "SELECT pg_stat_get_activity(pid) FROM (SELECT pid FROM dbe_perf.session WHERE state = 'active' AND query LIKE '%mv_sales_daily_summary%' LIMIT 1) t;"`，解析返回的复杂状态信息，发现会话在等待事件上并无特殊I/O或锁等待，更像是处于查询生命周期早期。2. 关键证据：在另一个会话中，直接执行一个被卡住的查询语句`SELECT * FROM mv_sales_daily_summary LIMIT 1;`，立即返回错误：`ERROR: relation "public.mv_sales_daily_summary" does not exist`。3. 确认对象删除：执行`gsql -d myapp_db -c "\d mv_sales_daily_summary"`，确认该物化视图不存在。4. 检查操作日志：与开发团队沟通后确认，约在40分钟前，一次误操作的部署脚本中包含了`DROP MATERIALIZED VIEW IF EXISTS mv_sales_daily_summary CASCADE;`语句。根因是物化视图`mv_sales_daily_summary`被删除，导致所有依赖它的查询因目标对象不存在而解析失败。应用层的重试机制在不断发起新查询，每个失败的查询都产生事务开销和WAL日志，并长期占用会话，最终导致数据库目录膨胀和磁盘空间告警。

### 修复措施

1. 立即联系应用运维团队，紧急停止报表应用的调度和重试。2. 清理无效会话：使用`SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE query LIKE '%mv_sales_daily_summary%' AND state = 'active';`终止所有相关查询会话。3. 从备份中恢复被删除的物化视图定义和数据（由于是物化视图，需要重建）。使用gs_dump的备份文件找到视图定义，或根据源码库中的DDL脚本重新创建：`gsql -d myapp_db -f recreate_mv_sales_daily_summary.sql`。4. 重新启动报表应用，观察查询恢复正常，磁盘空间增长停止。5. 后续优化：审查部署流程，增加高危操作（DROP、TRUNCATE）的二次确认；为应用查询增加更完善的错误处理机制，避免无限重试。

**修复操作**:

- 停止应用重试
- 终止阻塞会话
- 从备份恢复物化视图
- 重启应用
- 优化部署流程
