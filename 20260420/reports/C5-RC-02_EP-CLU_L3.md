# 大规模数据归档引发主备同步流量风暴致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `'localhost=192.168.1.10 localport=5433 remotehost=192.168.1.11 remoteport=5433'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 主库执行了大规模数据归档迁移任务，产生大量WAL日志，导致主备同步网络流量激增，瞬间占满主备间网络链路带宽。
- **OB-032** → **OB-033**: 网络带宽饱和导致网络设备（交换机）端口队列拥塞，部分数据包因缓冲区溢出而被丢弃，表现为网络丢包率上升。
- **OB-033** → **OB-039**: 网络丢包导致集群管理器（CM）与各数据节点（DN）之间的心跳包传输失败，多个DN的心跳响应连续超时。
- **OB-039** → **OB-040**: CM根据心跳超时策略，判定这些心跳超时的DN节点已故障下线，触发集群状态变更。
- **OB-040** → **OB-041**: 由于超过半数的DN被CM判定为下线，集群无法满足多数派存活要求，CM将集群状态置为不可用（Unavailable），停止所有读写服务。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: DBA通过 `gsql` 连接数据库，查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，未发现任何长时间运行的 `COPY`、`INSERT INTO ... SELECT` 或使用 `gs_dump/gs_restore` 工具的会话。同时检查后台任务日志，确认在故障时间段内没有计划内的数据迁移任务执行。因此排除了常规业务数据复制/迁移导致带宽占满的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示GaussDB集群状态变为“不可用”。所有业务应用连接数据库均失败，返回连接被拒绝错误。通过CM管理界面查看，集群状态显示为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先尝试通过 `cm_ctl query -Cv` 命令查看集群详细状态。发现3个DN（DN1, DN2, DN3）的状态为“Down”，CM日志显示检测到这些DN心跳超时。同时，网络监控显示主备节点间网络带宽利用率在故障前瞬间达到99%。

**观察到的现象**: OB-040, OB-039, OB-032

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
tail -100 /var/log/cm/cm_server.log
```

```sql
cat /proc/net/dev | grep eth0
```

**关键发现**: CM报告DN1、DN2、DN3心跳超时。主备间网络接口eth0的带宽使用率在故障时刻达到峰值。

**考虑的假设**: C5-RC-01, A2-RC-03
**排除的假设**: A2-RC-03: 分别登录DN1、DN2、DN3所在物理机，网络连通性测试（ping）正常，排除单个DN网络中断。

### 根因确认 [T+25m]

进一步分析网络流量构成。在备库节点上使用 `ss -tpn` 和 `iftop` 工具，发现主要流量来自主库IP的5433端口（WAL sender端口）。查询主库 `pg_stat_replication` 和 `pg_current_xlog_location`，发现备库的 `replay_lsn` 严重落后于主库的 `sent_lsn`，且 `write_lag` 和 `flush_lag` 持续增长。检查主库近期WAL生成量，发现故障前WAL生成速率异常激增。最终追溯到一条在故障时间点附近执行的、针对超大历史表（数TB）的 `DELETE FROM archive_table WHERE create_time < '2023-01-01'` 语句，该操作未分批，产生了海量WAL日志。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d mydb -c "SELECT query, query_start FROM dbe_perf.session_history WHERE query_start > now() - interval '1 hour' ORDER BY query_start DESC LIMIT 10;"
```

**确认根因**: C5-RC-02
**证据**: 1. 网络流量分析确认主备同步（WAL传输）是带宽占用主体。2. `pg_stat_replication` 显示复制延迟极高且持续增长。3. 会话历史查询定位到在故障时刻执行了产生巨量WAL日志的单条大范围DELETE操作。这导致主备同步数据量瞬间突增，压垮网络。

### 修复措施

1. 紧急联系网络团队，临时为主备同步链路增加带宽配额或启用QoS优先级。2. 在业务低峰期，通过CM手动将集群状态恢复（`cm_ctl switchover` 或重启下线的DN）。3. 优化数据归档策略：将大表DELETE操作改为分批执行（使用PL/pgSQL循环或工具分批），并严格控制每批提交的数据量。4. 设置 `max_standby_streaming_delay` 和 `wal_sender_timeout` 的合理值，避免网络拥塞导致不必要的DN下线。5. 对可能产生大量WAL的操作建立事前审批和监控机制。

**修复操作**:

- 临时调整网络带宽策略
- 执行集群恢复操作（cm_ctl switchover）
- 优化归档SQL为分批删除
- 调整数据库相关超时参数
