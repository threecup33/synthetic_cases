# 容灾倒换因备集群数据延迟失败导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-03** → **OB-055**: 在主生产集群因机房断电完全宕机后，触发容灾倒换。由于容灾备集群的DN节点在倒换前，其回放LSN（replay_lsn）落后于主集群最后发送的LSN（sent_lsn），数据同步存在较大差距，不满足接管条件，因此备DN拒绝提升为主DN。
- **OB-055** → **OB-041**: 在分布式GaussDB集群中，所有DN节点必须处于可用状态（Primary或Standby）才能提供完整服务。当主集群宕机，而备集群的DN因数据未追齐拒绝接管时，集群中无任何可用的DN节点，导致整个集群无法处理任何读写请求，进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态变更告警，显示生产集群状态为“不可用”。通过gsql尝试连接CN节点，连接被拒绝。通过集群管理工具cm_ctl查询集群状态，确认集群整体状态为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到容灾站点的管理节点，使用cm_ctl工具检查各节点状态。发现所有生产站点的DN节点状态均为“Unknown”（因机房断电离线）。容灾站点的DN节点状态为“Standby”，但未自动提升为“Primary”。进一步检查容灾DN的日志，发现大量关于“cannot promote standby because WAL replay has not caught up”的报错。

**观察到的现象**: OB-055

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h dr_cn1 -p 5432 -U monitor -d postgres -c "select node_name, node_type, status, synchronous_standby from pgxc_node;"
```

```sql
ssh dr_dn1 "tail -100 /gaussdb/data/dn1/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(promote|catch up|replay)'"
```

**关键发现**: 容灾DN节点日志明确显示拒绝提升（promote），原因为WAL回放未追上。生产集群DN全部失联，容灾DN处于Standby但拒绝接管，导致无可用DN。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-05
**排除的假设**: A5-RC-01 (容灾网络中断致数据未同步)：检查网络历史监控，容灾链路在故障前一直稳定，且DN日志显示其一直在接收并回放WAL，只是速度慢，并非网络中断。, A5-RC-05 (备集群资源不足无法启动)：检查容灾节点资源（CPU、内存、磁盘），均处于健康且低负载状态，资源充足。

### 根因确认 [T+20m]

为了确认数据延迟的程度，连接到容灾备DN，查询其当前的WAL回放位置，并与从生产集群最后归档的WAL日志名进行对比。同时检查容灾集群的复制槽信息，确认是否有WAL积压。

**确认根因**: A5-RC-03
**证据**: 1. 在容灾备DN上执行 `select pg_last_wal_replay_lsn();` 得到LSN A。
2. 从生产集群最后的归档日志文件名解析出其结束LSN B。
3. 计算LSN B与LSN A的差值，发现相差超过500GB的WAL数据量。
4. 查询 `pg_stat_replication` 历史记录（从监控系统）发现，在故障发生前数小时，主备复制延迟（OB-034）已在持续缓慢增长，但未触发告警阈值。最终，在主集群宕机时，备集群数据严重落后，不满足最小一致性要求，导致倒换失败。

### 修复措施

由于生产集群短期内无法恢复，决定强制提升容灾备集群，并接受数据丢失。随后进行数据修复。

**修复操作**:

- 使用 `gs_ctl promote -D /gaussdb/data/dn1` 强制提升容灾DN为主DN。
- 修改其他容灾节点（如其他DN、CN）的配置，指向新的主DN。
- 使用cm_ctl重新启动容灾集群。
- 集群恢复后，立即通知业务方存在数据丢失，并基于业务日志进行数据补偿。
- 事后优化：调整容灾监控，对复制延迟设置更严格的预警阈值；评估并优化备集群的I/O性能（OB-031）以加快回放速度。
