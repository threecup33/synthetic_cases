# 主备切换后复制延迟持续升高，排查发现旧主库脑裂导致复制中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(node_standby)`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5433 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-01** → **OB-035**: 在主备切换过程中，由于网络抖动或进程停止超时，旧主库进程未能完全停止，导致其WAL sender进程仍尝试向新主库（原备库）发送WAL日志。新主库拒绝来自旧主库的连接，导致WAL sender进程持续连接失败并断开。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备之间的物理复制链路中断，备库无法接收新的WAL日志。备库的replay_lsn位置停滞不前，而主库的sent_lsn位置持续增长，导致复制延迟（sent_lsn - replay_lsn）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟持续升高，已超过设定的10分钟阈值。告警信息显示备库的replay_lsn长时间未更新。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录到当前主库（node_primary，IP: 192.168.1.11）和备库（node_standby，IP: 192.168.1.10）进行排查。首先检查主库的WAL发送状态和备库的WAL接收状态。

**观察到的现象**: OB-035

**执行的命令**:

```sql
gsql -p 5432 -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, usesysid, usename, application_name, client_addr, client_port, backend_start, state FROM pg_stat_activity WHERE backend_type = 'walsender';"
```

```sql
gsql -p 5432 -d postgres -h 192.168.1.10 -c "SELECT pid, usesysid, usename, application_name, client_addr, client_port, backend_start, state FROM pg_stat_activity WHERE backend_type = 'walreceiver';"
```

```sql
gsql -p 5432 -d postgres -h 192.168.1.10 -c "SELECT * FROM pg_stat_get_wal_receiver();"
```

**关键发现**: 在主库（192.168.1.11）上查询pg_stat_replication，结果为空，表明当前没有活跃的WAL发送进程。在备库（192.168.1.10）上查询pg_stat_get_wal_receiver，显示walreceiver状态为‘stopped’。进一步检查主库的pg_stat_activity，发现存在一个状态为‘active’但client_addr指向备库IP（192.168.1.10）的walsender进程，但其sent_lsn远小于备库当前的replay_lsn，逻辑矛盾。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01（网络带宽不足致同步延迟）：检查网络监控，带宽使用率正常，无丢包。E1-RC-03（大事务致WAL日志量突增）：检查主库当前活动事务和WAL生成速率，均处于正常水平。

### 根因确认 [T+20m]

排查集群管理日志和数据库日志，发现约在告警前15分钟，曾因原主库（192.168.1.10）短暂无响应触发了一次自动切换。但切换后，原主库进程并未完全停止。

**确认根因**: D1-RC-01
**证据**: 1. 检查原主库（192.168.1.10）的pg_log，发现切换命令执行后，有日志显示‘received fast shutdown request’，但随后又有新的客户端连接日志，表明进程仍在服务。2. 使用cm_ctl query命令查看集群状态，显示当前主库为192.168.1.11，但192.168.1.10节点的状态显示为‘Unknown’，而非‘Standby’。3. 在现主库（192.168.1.11）上执行`ps aux | grep gaussdb`，确认只有一个主库进程。在原主库（192.168.1.10）上执行同样命令，发现也存在一个gaussdb进程，且监听5432端口。这证实了脑裂：旧主库未完全停止，仍在运行并尝试向新主库发送WAL，导致复制链路混乱和中断。

### 修复措施

强制停止旧主库进程，清理异常状态，并重建备库。

**修复操作**:

- 在原主库（192.168.1.10）上执行 `gs_ctl stop -D /gaussdb/data -m immediate` 强制停止数据库进程。
- 使用 `cm_ctl set --param --agent --server -k agent_report_interval -v 1s` 调整CM代理检测间隔（如需）。
- 清理旧主库数据目录（或使用gs_basebackup从当前主库重新搭建备库）：`rm -rf /gaussdb/data/*`。
- 从当前主库（192.168.1.11）执行备份以重建备库：`gs_basebackup -D /gaussdb/data -h 192.168.1.11 -p 5432 -U repluser`。
- 启动新的备库：`gs_ctl start -D /gaussdb/data -Z standby`。
- 验证复制状态：在主库执行 `SELECT * FROM pg_stat_replication;`，确认复制链路恢复正常，延迟逐渐清零。
