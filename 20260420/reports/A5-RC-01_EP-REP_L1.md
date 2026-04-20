# 容灾网络中断导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1 (standby1)`
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `sync`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-01** → **OB-035**: 容灾网络链路中断，导致主库的WAL sender进程无法与备库的WAL receiver进程建立或维持TCP连接，连接状态变为断开。
- **OB-035** → **OB-034**: WAL sender进程断开后，主库产生的WAL日志无法通过网络发送到备库，备库的replay_lsn停滞不前，而主库的sent_lsn持续增长，导致复制延迟（sent_lsn - replay_lsn）持续线性升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产主库与同城容灾备库之间的复制延迟持续升高，已超过设定的5分钟阈值，且延迟曲线呈线性增长趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录主库，检查复制状态。首先确认备库状态，发现备库状态异常。

**观察到的现象**: OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name = 'standby1';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

**关键发现**: pg_stat_replication视图查询结果为空，pg_stat_get_wal_senders视图显示对应备库的state为'disconnected'，且sent_lsn远大于备库最后报告的flush_lsn。这表明WAL发送进程已断开。

**考虑的假设**: A5-RC-01, E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：检查主备节点网络监控，发现当前网络带宽利用率极低，但存在大量TCP重传和连接超时，不符合带宽满的特征。, E1-RC-03 (大事务致WAL日志量突增)：检查主库当前活动事务和WAL生成速率（`SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as wal_size_mb;`），发现WAL生成速率平稳，无异常大事务。

### 根因确认 [T+15m]

进一步排查网络连通性。登录操作系统，尝试从主库节点直接连接备库节点的数据库端口和SSH端口。同时联系网络团队检查专线状态。

**确认根因**: A5-RC-01
**证据**: 1. 在主库节点执行 `nc -zv <备库IP> <数据库端口>` 和 `ssh <备库IP> echo test` 均失败，出现连接超时。2. 网络团队确认，连接主备数据中心的专用光纤因市政施工被意外挖断，导致网络完全中断。此网络中断直接导致了WAL sender进程无法维持连接，进而引发复制延迟无限增长。

### 修复措施

启动应急预案，切换至备用网络链路，并恢复数据同步。

**修复操作**:

- 1. 联系网络团队紧急启用备份的MPLS VPN线路，并修改主备库的`replconninfo`配置中的IP地址指向新链路。
- 2. 在主库执行 `gs_ctl reload` 使新的复制连接配置生效。
- 3. 观察`pg_stat_replication`视图，确认WAL sender进程重新建立连接，状态变为`streaming`。
- 4. 监控复制延迟，确认延迟开始下降并最终归零。
