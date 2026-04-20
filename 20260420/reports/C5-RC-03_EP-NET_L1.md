# 应用误操作全表查询导致数据库出口网络带宽饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-NET_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-03** → **OB-004**: 应用层发起一个未带WHERE条件的SELECT * FROM large_table查询，导致数据库需要从磁盘读取并处理海量数据行，生成巨大的结果集。查询执行时间因数据量巨大而显著增加。
- **OB-004** → **OB-032**: 数据库服务器将生成的超大结果集通过网络传输给客户端应用。由于结果集数据量巨大（例如数十GB），在传输过程中持续占用高带宽，导致数据库服务器出口网络带宽使用率迅速攀升至接近上限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库集群所在服务器的出口网络带宽使用率持续超过95%，接近1Gbps上限。告警持续了10分钟未恢复。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA首先登录到数据库服务器，使用系统命令（如iftop, nethogs）确认网络流量主要由数据库进程（gaussdb）产生，且目标IP为应用服务器。随后连接到数据库CN节点，检查当前活跃会话。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, application_name, client_addr, state, query_start, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT pg_size_pretty(pg_database_size('业务库名'));"
```

```sql
gsql -d postgres -p 25308 -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 5;"
```

**关键发现**: 发现一个来自应用服务器的会话，其SQL为`SELECT * FROM user_behavior_log;`，状态为`active`且已运行超过8分钟。`user_behavior_log`表是业务最大的表之一，大小约800GB。该会话的`client_sent`字节数（通过`pg_stat_activity`视图的`sent_count`字段估算）异常高，且持续增长。

**考虑的假设**: C5-RC-01, C5-RC-02, C5-RC-03
**排除的假设**: C5-RC-01：检查了gs_basebackup、逻辑复制等进程，未发现正在进行的大规模数据复制或迁移任务。, C5-RC-02：检查主备复制状态（`select * from pg_stat_replication;`），发现sent_lsn和replay_lsn差距正常，WAL发送速率平稳，未出现数据量突增。

### 根因确认 [T+15m]

与应用开发人员沟通后确认，该查询是一个新上线的数据导出功能，因代码逻辑错误（缺少分页和筛选条件）而错误地执行了全表扫描。数据库需要将800GB表的所有数据行通过网络发送给应用服务器，导致出口网络带宽被完全占用。

**确认根因**: C5-RC-03
**证据**: 1. 活跃会话的SQL为全表扫描大表。2. 网络监控显示流量目标IP与应用服务器一致。3. 应用日志证实了该时间点有全量数据导出任务启动。4. 终止该问题会话后，网络带宽使用率在1分钟内迅速下降至正常水平（<10%）。

### 修复措施

立即终止问题会话以释放网络带宽，修复应用代码逻辑，并建立查询审核机制。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid);`终止产生超大结果集的数据库会话。
- 与应用团队协作，修复数据导出功能，强制增加分页和必要的WHERE条件过滤。
- 在数据库层面，考虑对执行时间过长或预计返回行数过多的查询设置`statement_timeout`或通过资源管理（Resource Manager）进行限制。
- 建议应用端使用`gs_dump`进行大数据导出，或采用流式处理接口，避免在应用内存中缓存全部结果。
