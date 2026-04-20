# 网络带宽争抢导致主备复制延迟超阈值，触发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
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
  - `synchronous_commit` = `on`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5433 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5433`
  - `keepalive_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间的网络带宽被其他应用（如数据备份）大量占用，导致WAL日志传输速率远低于主库生成速率，备库回放位置持续落后于主库发送位置，复制延迟持续升高。
- **OB-034** → **OB-041**: 集群管理器（CM）检测到备库复制延迟超过设定的健康阈值（如`replconninfo`配置的`keepalive_timeout`），认为备库状态异常，无法作为有效副本参与多数派投票，导致集群无法满足多数派存活条件，从而进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产GaussDB集群状态为不可用（Degraded）。通过gsql连接主库失败，返回连接超时错误。集群管理工具`cm_ctl query`显示集群状态为`Unavailable`。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到数据库服务器，首先检查集群管理器状态和数据库进程。

**观察到的现象**: OB-034

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ps aux | grep gaussdb
```

```sql
gsql -d postgres -p 5432 -c "select * from pg_stat_replication;"
```

**关键发现**: `cm_ctl query`显示主节点状态为`Primary`，但备节点状态为`Unknown`，集群仲裁失败。数据库进程均存活。通过gsql直连主库端口5432成功，查询`pg_stat_replication`发现备库的`replay_lsn`与`sent_lsn`差距巨大，且`sync_state`可能已不是`sync`。

**考虑的假设**: E1-RC-02, E1-RC-03, E1-RC-01
**排除的假设**: E1-RC-02 (备库I/O能力不足)：检查备库`dbe_perf.session_iostat`和`iostat`命令，未发现磁盘I/O等待异常高或磁盘利用率饱和。, E1-RC-03 (大事务致WAL日志量突增)：查询主库`pg_current_xlog_location()`并与几分钟前的记录对比，WAL生成速率正常，未发现突增。

### 根因确认 [T+15m]

深入排查网络状况和备库同步详情。

**确认根因**: E1-RC-01
**证据**: 1. 在主库执行 `gsql -c \"select pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag from pg_stat_replication;\"`，观察到`replay_lag`持续增长至数分钟，远超阈值。
2. 在主备节点间使用`sar -n DEV 1`和`iftop`命令监控网络流量，发现eth0网卡在告警时间段内持续有接近千兆带宽的TCP流，非数据库同步流量。经查为同一宿主机上并发的`gs_basebackup`全量备份任务占用了大量带宽。
3. 暂停备份任务后，观察`pg_stat_replication`中的`replay_lag`开始快速下降，CM集群状态逐渐恢复为`Normal`。这证实了网络带宽不足是导致复制延迟并最终触发集群不可用的根本原因。

### 修复措施

修复网络带宽争抢问题，并优化备份策略。

**修复操作**:

- 立即暂停或终止正在进行的大流量备份任务。
- 为数据库同步网络配置流量控制（QoS），确保主备同步流量拥有最低带宽保障。
- 将大型备份作业安排在业务低峰期进行，并限制其备份速率（如使用`gs_basebackup`时结合`tar`和`pv`进行限速）。
- 检查并适当调整CM中关于复制延迟的健康检查阈值（需谨慎评估），但根本解决在于保障网络带宽。
