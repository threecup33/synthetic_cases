# 容灾网络中断导致备集群数据不同步，主集群故障后容灾倒换失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_size_for_xlog_replay` = `1GB`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5433 remotehost=192.168.2.10 remoteport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-01** → **OB-034**: 主集群与容灾备集群之间的网络中断，导致WAL日志无法通过网络传输到备集群，备集群的replay_lsn无法推进，与主集群的sent_lsn差距持续拉大，表现为复制延迟无限增长。
- **OB-034** → **OB-055**: 当主集群发生故障需要触发容灾倒换时，备集群CM组件检查备DN的数据同步状态，发现备DN的replay_lsn严重落后于主集群故障前的sent_lsn，数据同步差距超过预设的容灾切换阈值（如max_size_for_xlog_replay），因此备DN拒绝执行接管操作，以确保数据一致性。
- **OB-055** → **OB-041**: 由于所有备DN均因数据不同步而拒绝接管，集群中没有任何一个DN能够提升为主DN提供服务。CM无法完成主备切换，整个集群（包括CN）无法提供读写服务，客户端连接全部失败，集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产中心GaussDB集群状态为不可用（Status: Unavailable）。所有业务应用连接数据库失败，返回'Connection refused'或超时错误。CM管理界面显示集群状态异常。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态，发现主DN（在节点1）进程消失，备DN（在节点2、3）均处于Standby状态但未接管。尝试手动切换失败。检查容灾备集群（位于同城灾备中心）状态，发现其各DN也处于Standby状态，未自动提升为主。

**观察到的现象**: OB-055, OB-034

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
cm_ctl switchover -n 2 -D /gaussdb/data/dn1
```

```sql
gsql -h 灾备中心CN_IP -p 端口 -U monitor -c "select * from pg_stat_get_wal_senders();"
```

```sql
gsql -h 灾备中心CN_IP -p 端口 -U monitor -c "select application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn from pg_stat_replication;"
```

**关键发现**: 1. 生产集群主DN异常退出。2. 生产集群内备DN拒绝接管。3. 容灾备集群的pg_stat_replication视图中，来自原生产主集群的WAL sender连接已断开，且replay_lsn远小于最后一次记录的sent_lsn。

**考虑的假设**: A5-RC-03, A5-RC-04
**排除的假设**: A5-RC-03（备集群数据未追齐主集群）：需要排查为何未追齐。, A5-RC-04（倒换时主集群未完全停止）：通过cm_ctl query确认生产中心主DN进程已不存在，此假设不成立。

### 根因确认 [T+25m]

深入排查容灾备集群数据落后的原因。查询灾备中心数据库日志(pg_log)，发现大量'WARNING: could not receive data from WAL stream: Connection timed out'错误，时间点始于主集群故障前约2小时。同时，检查网络监控记录，发现两个数据中心之间的专线在对应时间点发生中断，持续约1小时50分钟，之后恢复。在此期间，容灾复制链路中断，备集群停止接收WAL。

**确认根因**: A5-RC-01
**证据**: 1. 灾备数据库日志(pg_log/xxx.csv)中连续出现网络超时错误，时间线与网络中断告警吻合。2. 通过gsql查询备集群当前各数据库的pg_current_xlog_location()与生产集群故障时刻的pg_stat_get_wal_senders()中最后发送的sent_lsn对比，差距超过500GB，远超max_size_for_xlog_replay（1GB）阈值。3. 网络设备日志确认了跨中心专线中断事件。

### 修复措施

由于容灾备集群数据差距过大，无法满足一致性要求的自动切换。采取紧急恢复措施：1. 优先修复生产中心集群。通过cm_ctl启动原生产集群的备DN之一（如节点2）为强制主DN（使用build模式重建其他副本）。2. 业务恢复至生产中心新主集群。3. 待生产集群稳定后，基于当前时间点，使用gs_basebackup重新搭建容灾备集群，重建复制关系。4. 与网络团队复盘，为数据库容灾链路增加冗余路径并设置更敏感的网络质量监控。

**修复操作**:

- 在生产中心节点2执行：cm_ctl start -n 2 --mode=primary -D /gaussdb/data/dn1
- 重建其他副本：gs_ctl build -b full -D /gaussdb/data/dn1_on_node3 -Z dn
- 暂停原容灾链路。
- 在容灾中心，使用gs_basebackup从新的生产主DN拉取全量备份重建备集群：gs_basebackup -h 新主IP -p 端口 -U repl -D /new_standby_data -X stream
- 配置新的replconninfo，启动容灾备集群。
