# 网络带宽争抢导致主备延迟与查询性能下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `100GB`
  - `replconninfo1` = `'localhost=192.168.1.10 localport=5432 localheartbeatport=5434 localservice=5432 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5434 remoteservice=5432'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间的网络带宽被其他应用（如数据迁移）大量占用，导致WAL日志传输速率受限，备库接收和回放WAL的速度远低于主库生成WAL的速度，复制延迟持续增加。
- **OB-034** → **OB-025**: 由于复制延迟持续存在，主库无法及时清理已发送但尚未在备库持久化的WAL日志文件（根据max_size_for_xlog_prune机制），导致pg_xlog目录下的WAL文件不断累积，目录大小异常增长。
- **OB-025** → **OB-004**: WAL目录空间占用过高，影响了同一块物理磁盘上其他数据文件的I/O性能。同时，数据库在检查点（checkpoint）时需要扫描更多的WAL文件，加剧了I/O争用，导致业务查询的响应时间普遍升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个核心业务查询的响应时间（P99）从平时的50ms左右飙升至2秒以上，部分前端页面加载超时，用户投诉增多。通过gsql连接数据库执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查数据库内部状态，排除SQL执行计划、锁、资源等待等常见问题。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' AND wait_event IS NOT NULL LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM dbe_perf.stat_all_tables WHERE seq_scan > 1000 ORDER BY seq_tup_read DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('业务库'));"
```

```sql
gsql -d postgres -c "SELECT slot_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS replication_lag FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

**关键发现**: 1. 未发现大量锁等待或异常等待事件。2. 未发现突增的全表扫描。3. 数据库总大小稳定。4. 关键发现：pg_stat_replication视图中，备库的replay_lsn严重落后于主库的sent_lsn，延迟量（pg_wal_lsn_diff）达到约50GB，且持续扩大。备库状态为'streaming'。

**考虑的假设**: E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-02: 检查备库节点磁盘I/O使用率（iostat）和CPU，均处于正常水平，排除备库I/O能力不足。, E1-RC-03: 查询dbe_perf.statements寻找近期大事务，未发现单个体量异常的事务，排除大事务导致WAL突增。

### 根因确认 [T+25m]

聚焦于主备延迟的根本原因。检查主库WAL目录和网络状况。

**确认根因**: E1-RC-01
**证据**: 1. 在主库执行 `du -sh /gaussdb/data/db1/pg_xlog`，发现WAL目录大小已超过80GB，远超正常范围（OB-025）。2. 在主库节点使用 `iftop -i eth0` 实时监控网络流量，发现除数据库复制端口（5432）流量外，还存在一个持续的高带宽（约800Mbps）TCP流流向另一个非数据库IP地址，几乎占满了1Gbps的网络带宽。经与系统组确认，该流量是另一个部门临时发起的数据迁移任务。3. 在业务低峰期暂停该数据迁移任务后，观察到主备延迟开始稳步下降，WAL目录大小也逐渐回落，业务查询响应时间同步恢复正常。这证实了网络带宽不足是导致复制延迟和后续性能问题的根本原因。

### 修复措施

临时与长期措施结合，解决带宽争抢问题并优化监控。

**修复操作**:

- 立即与相关团队协调，将数据迁移任务调整至业务绝对低峰期（如凌晨）执行，并对其网络流量进行限速（如限制为200Mbps），确保数据库复制有基本保障带宽。
- 在数据库监控平台中，增加对 `pg_stat_replication` 中 `pg_wal_lsn_diff` 指标的持续监控和告警，阈值设置为10GB。
- 增加对主库 `pg_xlog` 目录大小的监控告警。
- 评估并优化 `max_size_for_xlog_prune` 参数，在磁盘空间充足的情况下适当调高，为处理临时性延迟提供更大缓冲。
