# 主备复制延迟因超大结果集查询与高并发挤占网络带宽导致

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `5000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-03** → **OB-004**: 业务应用发起大量返回超大结果集的查询（如 SELECT * FROM large_table），需要从数据库读取大量数据并通过网络传输给客户端，导致查询整体耗时显著增加。
- **B1-RC-10** → **OB-005**: 应用连接池配置过大，导致大量并发连接涌入数据库，每个连接都执行查询，线程池资源被占满，新查询进入队列等待，表现为长时间running。
- **OB-004** → **OB-032**: 大量超大结果集查询同时执行，需要将海量数据通过网络从数据库服务器传输到应用服务器，瞬间占用了主备节点间以及数据库与应用服务器间的网络带宽。
- **OB-005** → **OB-032**: 大量长时间运行的查询持续占用连接并传输数据，使得网络带宽被长时间、高负荷占用，无法释放给其他进程（如WAL sender）。
- **OB-032** → **OB-033**: 网络带宽持续饱和导致交换机/网卡缓冲区溢出，开始丢弃数据包，网络设备监控显示丢包率上升。
- **OB-033** → **OB-035**: 网络丢包导致主库的WAL sender进程与备库的WAL receiver进程之间的TCP连接不稳定，最终因重传超时而断开连接。
- **OB-035** → **OB-036**: WAL sender进程断开后，主库产生的WAL日志暂时无法发送到备库，导致备库的replay_lsn（已回放位置）远远落后于主库最新的sent_lsn（已发送位置）。
- **OB-036** → **OB-034**: 备库回放位置持续落后于主库日志发送位置，通过 `gs_ctl query -D <备库数据目录>` 或查询 `pg_stat_replication` 视图，可观察到 `replay_lag` 指标持续增长，即复制延迟升高。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 检查后台进程和作业记录，未发现正在运行的 `gs_dump`、`gs_basebackup` 或跨集群数据同步任务。查询 `pg_stat_activity` 视图，`application_name` 字段未显示备份或迁移工具标识。`dbe_perf.operator_history` 中近期也无大量数据导出类算子记录。

### 假设 2: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034, OB-036
- 排除证据: 分析主库WAL生成速率。使用 `gsql` 连接主库查询 `SELECT pg_current_xlog_location(), pg_xlog_location_diff(pg_current_xlog_location(), '0/0')/1024/1024 as wal_size_mb;` 并间隔采样，发现WAL生成速率（MB/s）与平日基线相比并无异常突增，排除因业务写入激增导致同步数据量大的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主备集群间复制延迟持续超过5分钟，且延迟量（replay_lag）仍在不断增长。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录主库，检查复制状态和网络状况。

**观察到的现象**: OB-036, OB-035, OB-032

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"
```

```sql
ssh 192.168.1.10 "sar -n DEV 1 5"
```

**关键发现**: 1. `pg_stat_replication` 显示备库的 `replay_lsn` 严重落后于 `sent_lsn`，且 `state` 从 'streaming' 变为 'catchup' 后又变为 'startup'，最后查询不到记录，疑似WAL sender断开。2. 主库网络接口 `eth0` 的 `rxkB/s` 和 `txkB/s` 均接近千兆网卡上限（约117MB/s），利用率超过95%。

**考虑的假设**: C5-RC-01, C5-RC-02
**排除的假设**: C5-RC-01：排查后无数据迁移任务。C5-RC-02：WAL生成速率正常。

### 排查过程 [T+15m]

排除常见原因后，聚焦于当前活跃查询。检查数据库负载和网络设备。

**观察到的现象**: OB-004, OB-005, OB-033

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, client_addr, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
ssh 192.168.1.10 "ping -c 10 -s 1472 192.168.1.11"
```

```sql
检查交换机端口统计信息（通过SNMP或CLI）
```

**关键发现**: 1. 发现大量来自同一应用服务器IP的活跃连接，执行着类似的 `SELECT * FROM t_big_report WHERE ...` 查询，该表有数亿行。2. 主备间网络ping测试出现少量丢包和延迟抖动。3. 交换机端口统计显示输出方向（主库->应用）和主备间方向均有大量输出帧和少量CRC错误/丢包计数。

**考虑的假设**: B1-RC-10, C5-RC-03

### 根因确认 [T+25m]

综合分析，确认根因。

**确认根因**: C5-RC-03, B1-RC-10
**证据**: 1. 应用日志确认，在告警时间点启动了一个新的报表生成任务，该任务并发发起数百个连接，每个连接都执行全表扫描查询 `t_big_report`，结果集平均超过100MB。2. `pg_stat_activity` 中这些查询的 `state` 长时间为 'active'，且 `sent_lsn` 不前进，说明它们正忙于向客户端发送数据。3. 网络带宽被这些查询结果传输完全占满，导致WAL sender进程网络资源不足，TCP连接因丢包和超时而中断，进而引发复制延迟。两个根因（超大结果集查询和高并发连接）共同作用，导致网络饱和与复制异常。

### 修复措施

临时与长期修复措施。

**修复操作**:

- 1. 【紧急】联系应用方立即停止异常的报表生成任务。
- 2. 【临时】重启主库的WAL sender进程（通过重启备库或使用 `gs_ctl reload` 触发重连），恢复主备复制。
- 3. 【优化】建议应用修改查询：a) 为报表查询添加必要的索引和条件限制返回行数。b) 使用分页查询。c) 将报表生成改为异步任务，通过游标或中间表分批处理。
- 4. 【配置】评估并合理设置应用连接池大小，避免瞬时过高并发。考虑在数据库层面使用资源负载管理（Resource Load Management）对报表类查询进行限流。
