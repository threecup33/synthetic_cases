# 应用批量查询返回超大结果集导致数据库网络出口带宽饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-NET_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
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
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-03** → **OB-004**: 应用端发起大量返回结果集巨大的查询（如 SELECT * FROM large_table），数据库需要从磁盘读取大量数据并通过网络传输给客户端，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-018**: 由于查询响应时间变长，大量查询在数据库端长时间处于 active 执行状态，无法快速完成，导致 pg_stat_activity 视图中积累了大量活跃会话。
- **OB-018** → **OB-005**: 大量活跃查询并发执行，争抢数据库的 CPU、I/O 和网络发送缓冲区资源。部分查询在等待网络发送缓冲区可用时，表现为长时间 running 但无实际进展。
- **OB-005** → **OB-033**: 网络发送缓冲区持续满载，导致 TCP 窗口变小，网络拥塞加剧，进而引发网络设备（如交换机）的端口队列溢出，出现丢包现象。
- **OB-033** → **OB-032**: 网络丢包触发 TCP 重传机制，重传的数据包进一步加剧了网络链路的实际流量负载，使得监控系统显示的网络带宽使用率持续接近物理上限。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-033
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.session_stat 和 pg_stat_activity 视图，未发现长时间运行的 COPY、INSERT ... SELECT 或 gs_basebackup 等数据迁移进程。同时，检查 pg_stat_replication，主备同步流量（sent_lsn - replay_lsn）产生的WAL数据量在正常范围内，与观测到的持续高带宽流量不匹配。排除了数据复制/迁移任务导致带宽饱和的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到网络监控告警，显示数据库主节点所在服务器的 eth0 网卡出方向带宽使用率持续超过 95%，接近 1Gbps 上限。告警持续了 15 分钟未恢复。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA 首先登录数据库服务器，使用操作系统命令（如 sar, iftop）确认了网卡带宽使用率极高，且丢包率（OB-033）开始上升。初步怀疑是数据库内部的数据复制或备份任务导致。
1. 检查主备复制状态：`gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"` 结果显示备库同步正常，延迟很小，WAL发送流量不大。
2. 检查是否有备份任务：`ps aux | grep -E '(gs_basebackup|gs_dump)'` 未发现相关进程。
3. 考虑误导假设 C5-RC-01（大量数据复制/迁移），但上述检查未发现证据。
4. 转而检查数据库内部活跃会话：`gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY backend_start;"` 发现大量来自同一应用的会话，执行着类似的 `SELECT * FROM t_report_data WHERE create_date > '2023-01-01'` 查询，状态为 active，已运行数分钟。这就是 OB-018 现象。

**观察到的现象**: OB-033, OB-018

**执行的命令**:

```sql
sar -n DEV 1 5
```

```sql
iftop -i eth0
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
ps aux | grep -E '(gs_basebackup|gs_dump)'
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY backend_start;"
```

**关键发现**: 1. 网络带宽饱和且丢包。2. 主备复制正常，无备份任务。3. 存在大量并发活跃查询，均来自报表应用，查询一个大表的历史全量数据。

**考虑的假设**: C5-RC-01
**排除的假设**: C5-RC-01：未发现数据复制/迁移进程，主备同步流量正常。

### 根因确认 [T+20m]

DBA 选取其中一个活跃会话，查看其详细执行状态和计划。发现这些查询虽然显示为 active，但通过 `pg_stat_activity` 的 `wait_event_type` 和 `wait_event` 字段观察，部分会话在等待 'ClientRead' 或 'NetSend'。这表明数据库已将数据从磁盘读出并处理完毕，正尝试通过网络发送给客户端，但客户端接收速度慢或网络拥塞导致发送缓冲区满，查询卡在发送结果阶段（OB-005）。进一步估算 `t_report_data` 表在条件 `create_date > '2023-01-01'` 下的数据量，发现结果集超过 10GB。大量此类查询并发执行，其返回的超大结果集瞬间占满了数据库服务器的网络出口带宽。

**确认根因**: C5-RC-03
**证据**: 1. 活跃会话查询内容为全表扫描大表。2. 会话状态为 active 但等待事件为网络相关（ClientRead/NetSend）。3. 估算单个查询返回数据量巨大（10GB+）。4. 并发大量此类查询的时间点与网络带宽告警时间点完全吻合。

### 修复措施

立即联系应用开发团队，停止异常的批量全量数据拉取任务。短期措施：在数据库层面，使用 `pg_terminate_backend()` 终止部分正在发送超大结果集的会话，缓解网络压力。长期措施：1. 优化报表应用，改为分页查询或增量拉取。2. 在数据库前端部署连接池或代理，对返回结果集大小进行限制。3. 考虑将此类离线报表查询路由到只读备库执行，与主库在线业务隔离。

**修复操作**:

- 使用 gsql 执行 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = 'ReportApp' AND state = 'active' AND query LIKE '%SELECT * FROM t_report_data%';` 终止部分会话
- 与应用团队沟通，修复代码，增加查询条件限制和分页逻辑
- 评估并配置连接池（如 pgpool-II）的结果集限制功能
