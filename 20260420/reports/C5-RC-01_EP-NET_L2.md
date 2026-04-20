# 数据迁移任务抢占带宽导致主备延迟与查询性能下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-NET_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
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
  - `synchronous_standby_names` = `'*'`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-01** → **OB-034**: 主备节点间用于同步的WAL日志流，因网络带宽被大量数据复制任务抢占，导致传输速率下降，备库接收和回放WAL的速度慢于主库产生WAL的速度，复制延迟持续增加。
- **OB-034** → **OB-004**: 由于主备复制延迟高，主库需要为备库保留更多的WAL日志，无法及时清理。这导致主库的pg_xlog/pg_wal目录占用增加，可能影响其他I/O操作。同时，应用层若配置了读写分离，部分读请求路由到延迟高的备库，会直接导致查询响应时间升高。
- **OB-004** → **OB-032**: DBA在收到业务侧关于查询慢的反馈后，进行系统性排查。通过检查操作系统网络监控（如iftop, sar）或集群管理工具，发现主备节点间网络接口的带宽使用率持续接近物理上限，这是导致前述复制延迟和查询慢的根本物理层现象。

## 诊断过程

### 告警触发 [T+0m]

DBA首先收到网络监控系统的告警，提示数据库主节点（IP: 10.0.0.1）与备节点（IP: 10.0.0.2）之间的网络链路带宽使用率持续超过90%，接近1Gbps上限。同时，业务系统开始报告部分查询响应变慢。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库集群状态和性能视图，以定位查询变慢的原因。

**观察到的现象**: OB-004, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_statement_complex_runtime ORDER BY start_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT local_role, db_state, sync_state FROM pg_stat_get_stream_replications();"
```

```sql
gsql -d postgres -c "SELECT sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

**关键发现**: 1. 活动会话中有多个长时间运行的查询，但无明显锁等待。2. 全局语句视图中，近期完成的查询平均耗时显著高于基线。3. 复制状态显示备库处于同步模式，但replay_location明显落后于sent_location，复制延迟（sent_location - replay_location）持续增长，已达GB级别。

**考虑的假设**: B1-RC-01, B1-RC-02, C5-RC-02
**排除的假设**: B1-RC-01 (缺少必要索引)：检查慢查询的执行计划，未发现全表扫描，索引使用正常。, B1-RC-02 (统计信息滞后)：对相关表执行`ANALYZE`后，查询计划未改变，性能无改善。, C5-RC-02 (主备同步数据量突增)：检查主库WAL生成速率（`pg_current_xlog_insert_location`变化），未发现异常突增，排除业务写入激增导致。

### 根因确认 [T+20m]

排除了数据库内部常见原因后，DBA将注意力转向外部网络流量。结合最初的网络告警，深入排查占用带宽的进程。

**确认根因**: C5-RC-01
**证据**: 在数据库主节点上执行 `sudo iftop -P -i eth0`，观察到除了数据库端口（如5432）的常规WAL流复制流量外，存在一个持续、高带宽的TCP连接，目标端口为备库的ssh端口（22）。进一步使用 `sudo lsof -i :22` 和 `ps aux` 命令追踪，确认该连接是一个由运维脚本发起的 `gs_basebackup` 全量备份任务，正在将主库数据全量拉取到备节点所在服务器的另一个目录，用于创建新的测试环境。此任务消耗了超过800Mbps的带宽，严重挤占了主备同步所需的网络资源。

### 修复措施

立即与发起备份的运维人员沟通，协商暂停或限速该备份任务。

**修复操作**:

- 使用 `kill` 命令终止了正在进行的 `gs_basebackup` 进程。
- 协调运维团队，将大规模数据备份/迁移任务安排在业务低峰期进行，并使用 `trickle` 或 `wondershaper` 等工具对备份进程进行带宽限速，确保为数据库主备同步预留足够的网络带宽。
- 监控网络带宽使用率，确认主备复制延迟开始下降并逐渐恢复正常。业务查询响应时间也随之恢复。
