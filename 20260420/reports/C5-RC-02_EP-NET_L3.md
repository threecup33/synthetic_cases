# 主备同步WAL激增导致网络带宽饱和与业务查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-NET_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_wal_senders` = `8`
  - `synchronous_commit` = `on`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-02** → **OB-034**: 主备同步的WAL数据量在短时间内急剧增加，超过了备库回放进程的处理能力，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟不断累积。
- **OB-034** → **OB-033**: 主库为了追赶延迟，WAL sender进程会以最大速率发送WAL数据，导致主备间网络链路持续满载。网络设备在高负载下出现队列溢出，导致丢包率上升。
- **OB-033** → **OB-004**: 网络丢包导致TCP重传，增加了应用层（数据库连接）的响应延迟。同时，主备同步占用了大量网络带宽，导致业务查询的网络I/O等待时间变长，整体查询响应时间升高。
- **OB-004** → **OB-005**: 部分对网络延迟敏感的复杂查询（如涉及多表关联或返回大量数据的查询），在响应时间异常升高后，最终表现为在pg_stat_activity中长时间处于‘active’状态，看起来无进展。
- **OB-005** → **OB-032**: DBA在排查语句Hang问题时，通过系统监控工具（如iftop, nethogs）发现主备节点间的网络流量异常高，占用了接近物理带宽上限，从而定位到网络带宽饱和这一表象。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: DBA通过gsql连接到主库，查询`dbe_perf.session_stat`和`pg_stat_activity`，未发现任何长时间运行的`COPY`、`INSERT ... SELECT`或使用`gs_dump`/`gs_restore`工具的会话。同时检查了后台任务调度记录，确认在告警时间段内没有安排数据迁移作业。因此排除了人为或应用层发起的数据复制操作。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库主节点（IP: 10.0.0.1）与备节点（IP: 10.0.0.2）之间的千兆网络链路带宽使用率持续超过95%，告警阈值是90%。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA首先怀疑是业务层的数据迁移或批量操作导致。登录主库，检查当前活跃会话和近期任务。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, state, query, now()-query_start AS duration FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.session_stat WHERE current_statement LIKE '%COPY%' OR current_statement LIKE '%INSERT INTO%SELECT%';"
```

**关键发现**: 未发现长时间运行的数据复制类SQL。但注意到多个业务查询的`duration`字段显示响应时间比平时长很多（从秒级变为分钟级）。同时，应用侧开始报告部分查询超时。

**考虑的假设**: C5-RC-01
**排除的假设**: C5-RC-01：排查未发现任何数据复制/迁移任务，相关会话和作业记录为空。

### 排查过程 [T+15m]

排除业务层原因后，DBA将注意力转向数据库内部。检查主备复制状态和网络质量。

**观察到的现象**: OB-033, OB-034

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, sent_location, write_location, flush_location, replay_location, sync_state FROM pg_stat_replication;"
```

```sql
ssh 10.0.0.1 "ping -c 10 10.0.0.2 | grep 'packet loss'"
```

```sql
ssh 10.0.0.1 "sar -n DEV 1 5 | grep -E '(eth0|IFACE)'"
```

**关键发现**: 1. 主备复制状态显示，备库的`replay_location`严重落后于主库的`sent_location`，延迟（`sent_location` - `replay_location`）达到数百MB且仍在增长（OB-034）。2. ping测试显示有约0.5%的丢包（OB-033）。3. sar命令确认eth0网卡发送速率接近千兆线速。

### 根因确认 [T+25m]

DBA深入分析WAL生成速率，以定位同步数据量突增的源头。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 AS total_wal_mb;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT schemaname, relname, n_tup_ins+n_tup_upd+n_tup_del AS total_changes FROM pg_stat_user_tables ORDER BY total_changes DESC LIMIT 5;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_stat_bgwriter WHERE checkpoints_timed+checkpoints_req > 0 ORDER BY stats_reset DESC LIMIT 1;"
```

**确认根因**: C5-RC-02
**证据**: 1. 对比一小时前后的`total_wal_mb`，发现WAL增长了约50GB，远超平时每小时约5GB的水平。2. `pg_stat_user_tables`显示，某张核心业务表（`user_operation_log`）的`total_changes`在过去一小时内激增了数千万，是平时的10倍以上。经与应用开发确认，该时段有一个未通知的、逻辑有误的批量任务在持续更新此表，且未使用批量提交，产生了海量的WAL日志。这直接导致了主备同步数据量（WAL）的突增。

### 修复措施

紧急停止异常的批量任务，并优化后续批量操作。

**修复操作**:

- 协调应用负责人，立即停止并回滚有问题的批量更新任务。
- 在业务低峰期，建议开发将大批量DML操作改为分批提交，并评估使用临时表或`UNLOGGED`表以减少WAL生成的可能性。
- 短期监控：增加对`pg_stat_replication`中复制延迟的告警，并监控核心表的DML变化速率。
