# 容灾网络中断导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(standby1)`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5435 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5436`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-01** → **OB-035**: 容灾网络链路中断，导致主库的WAL sender进程无法与备库的WAL receiver进程建立或维持TCP连接，连接状态变为断开。
- **OB-035** → **OB-036**: WAL sender进程断开后，主库产生的WAL日志（sent_lsn）无法通过网络传输到备库，而备库只能回放已接收到的WAL日志（replay_lsn），导致replay_lsn停滞不前，与主库的sent_lsn差距持续拉大。
- **OB-036** → **OB-034**: replay_lsn与sent_lsn的差值（即未应用的WAL日志量）持续增大，通过查询`pg_stat_replication`视图计算出的复制延迟（`sent_lsn - replay_lsn`）会持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟持续升高，已超过设定的阈值（例如10分钟）。告警显示延迟曲线呈线性增长趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，检查主备复制状态。

**观察到的现象**: OB-036

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

**关键发现**: 查询结果显示，备库的`state`字段为`'startup'`或`'catchup'`，`sent_lsn`和`replay_lsn`的值差距巨大且`replay_lsn`长时间未变化。`client_addr`指向的备库IP地址无法ping通。

**考虑的假设**: A5-RC-03, E1-RC-01, A5-RC-01
**排除的假设**: A5-RC-03: 备集群数据未追齐主集群。排除原因：备库的`replay_lsn`完全停滞，表明不是追赶速度慢，而是根本没有新数据流入。, E1-RC-01: 网络带宽不足致同步延迟。排除原因：网络监控显示容灾链路带宽使用率为0%，且存在大量TCP重传和连接超时，表明是链路中断而非带宽不足。

### 根因确认 [T+15m]

进一步检查主库的WAL sender进程状态和操作系统网络连接。

**确认根因**: A5-RC-01
**证据**: 1. 在主库执行 `ps aux | grep walsender`，发现对应的WAL sender进程状态为`S`（休眠），但通过`ss -antp | grep :5432`查看，与备库IP:5432的TCP连接状态为`ESTABLISHED`（假连接）或已断开。
2. 联系网络团队核查，确认主备数据中心之间的专线光纤在T时刻前因施工被意外切断，导致网络完全中断。这直接导致了主库的WAL sender进程（OB-035）无法向备库发送数据，进而引发复制延迟（OB-034）。

### 修复措施

修复网络链路，并验证复制状态恢复。

**修复操作**:

- 1. 协调网络团队紧急修复被切断的光纤。
- 2. 网络恢复后，在主库执行 `gs_ctl reload` 以重新加载配置并尝试重建复制连接。
- 3. 观察 `pg_stat_replication` 视图，确认 `state` 变为 `'streaming'`，且 `replay_lag` 逐渐减少直至恢复正常。
- 4. 检查备库日志，确认WAL receiver进程重新建立连接并开始接收和应用WAL日志。
