# 应用误操作触发全表查询，超大结果集挤爆网络带宽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-NET_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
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
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-03** → **OB-004**: 应用层发起一个未带WHERE条件的SELECT * FROM large_table查询，需要从磁盘读取并处理海量数据行，导致单个查询的响应时间急剧增加。
- **OB-004** → **OB-005**: 由于查询结果集巨大，数据库服务器需要将结果通过网络发送给客户端。客户端接收缓冲区有限或处理速度慢，导致数据库端的发送缓冲区被填满，TCP滑动窗口停滞，查询进程在发送数据阶段长时间处于‘running’状态，等待网络层将数据推送出去。
- **OB-005** → **OB-032**: 多个此类超大结果集查询并发执行，持续向网络接口发送海量数据包，迅速占满服务器出口带宽，导致网络监控告警触发。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库集群所在服务器的出口网络带宽使用率持续超过95%，接近物理上限。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA首先怀疑是主备同步或数据迁移任务导致。登录主CN节点，使用gsql检查主备复制状态和当前活跃会话。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT sender_pid, local_role, peer_role, state FROM pg_stat_get_wal_senders();"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. pg_stat_activity显示有多个来自同一应用IP的会话，状态为‘active’，查询语句均为`SELECT * FROM user_behavior_log`（一个记录用户行为的大表，约50亿行）。2. 主备同步状态正常，WAL发送进程状态为‘streaming’，无积压。3. CM显示所有DN节点状态正常，无降级。排除了主备同步（C5-RC-02）和数据迁移（C5-RC-01）的假设。

**考虑的假设**: C5-RC-02, C5-RC-01
**排除的假设**: C5-RC-02：备库同步流正常，无延迟。C5-RC-01：近期无计划内的数据迁移任务。

### 根因确认 [T+15m]

DBA进一步分析问题查询。发现这些查询均未带任何过滤条件，旨在全表导出。检查表大小和查询执行计划。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_relation_size('user_behavior_log'));"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM user_behavior_log LIMIT 1000;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM user_behavior_log;"
```

**确认根因**: C5-RC-03
**证据**: 1. 表`user_behavior_log`大小超过2TB。2. 执行计划显示为全表顺序扫描（Seq Scan）。3. 与应用团队确认，其新上线的数据分析模块存在代码缺陷，错误地循环发起全表查询，而非分批拉取。每个查询需要返回约2TB的原始数据，多个查询并发，导致网络出口带宽被这些超大结果集的传输完全占用。

### 修复措施

立即终止问题查询，修复应用代码，并优化查询方式。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid)`终止所有正在执行的`SELECT * FROM user_behavior_log`会话。
- 联系应用团队紧急修复代码，将全表拉取改为基于索引或分区的分批查询，并增加查询条件。
- 在数据库层面，考虑对执行时间过长或返回行数过多的查询设置资源限制，例如通过`statement_timeout`或`max_rows_to_read`（如果版本支持）进行约束。
- 建议应用侧使用`gs_dump`进行数据导出，或使用游标分批获取数据。
