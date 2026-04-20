# 跨数据中心数据迁移导致网络拥塞，引发主备延迟及查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `synchronous_commit` = `on`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 跨数据中心的数据迁移任务（使用gs_dump/gs_restore）持续产生大量网络流量，导致数据库节点间网络带宽被大量占用。
- **OB-032** → **OB-033**: 网络带宽饱和导致交换机/路由器端口队列拥塞，部分数据包因缓冲区溢出或队列延迟过长而被丢弃，丢包率上升。
- **OB-033** → **OB-034**: 网络丢包导致主备同步的WAL日志传输失败或重传，WAL sender进程需要等待TCP重传或ACK，使得备库接收和回放WAL的速度变慢，复制延迟持续升高。
- **OB-034** → **OB-005**: 对于启用了同步提交（synchronous_commit）的事务，主库需要等待至少一个备库的WAL回放确认。由于复制延迟高，主库上的这些事务会长时间等待备库的ACK，表现为语句长时间running无进展。
- **OB-005** → **OB-004**: 大量事务因等待同步提交确认而长时间运行，阻塞了后续查询的提交或锁资源，导致应用端感知到的整体查询响应时间异常升高。

## 误导假设

### 假设 1: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034
- 排除证据: 通过查询 `pg_stat_replication` 视图，发现 `sent_lsn` 与 `write_lsn` 的差距（即网络传输延迟）远大于 `write_lsn` 与 `replay_lsn` 的差距（即备库回放延迟），且 `pg_current_xlog_location()` 的增长速率与业务负载匹配，并无异常突增。同时，检查 `pg_stat_database` 发现近期没有产生大量WAL日志的批量更新或大事务。因此，复制延迟主要由网络传输问题引起，而非主库WAL生成量突增。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个关键业务接口响应时间从平均50ms飙升至5秒以上，部分前端页面加载超时。通过监控平台查看数据库指标，发现平均查询响应时间（`pg_stat_database`中的`blk_read_time` + `blk_write_time`）曲线异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql连接数据库，检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted OR mode LIKE '%Exclusive%';"
```

**关键发现**: 发现大量会话状态为 `active`，但 `wait_event_type` 为 `IPC`，`wait_event` 为 `SyncRep`，表明它们在等待同步复制的确认。同时，`pg_stat_replication` 显示备库的 `replay_lag` 高达数分钟。

**考虑的假设**: C5-RC-02, C5-RC-01
**排除的假设**: C5-RC-02 (通过检查WAL生成速率和备库回放延迟，排除了主库数据变更突增导致延迟的可能性，详见 red_herrings 部分)

### 根因确认 [T+25m]

DBA怀疑是网络问题。首先检查数据库服务器网络指标，然后排查网络中的其他流量。

**确认根因**: C5-RC-01
**证据**: 1. 在数据库服务器上运行 `sar -n DEV 1`，发现主备间网卡（eth0）的 `rxkB/s` 和 `txkB/s` 持续接近千兆网卡上限（~115MB/s），利用率超过95%。
2. 使用 `netstat -s | grep -E 'segments retransmited|packet errors'` 发现TCP重传段数量在近期显著增加。
3. 联系系统管理员，从网络设备监控中发现同一时段、同一物理链路上存在一个从生产库到容灾库的 `gs_dump | gzip` 管道任务，该任务已持续运行2小时，旨在迁移一个2TB的大表。此任务占用了绝大部分跨数据中心带宽。
4. 暂停该数据迁移任务后，网络带宽使用率立刻下降至正常水平，`pg_stat_replication` 中的 `replay_lag` 在几分钟内迅速减少至毫秒级，应用查询响应时间也恢复正常。

### 修复措施

定位到根因是计划外的数据迁移任务与在线业务争抢带宽。

**修复操作**:

- 立即与业务方沟通，暂停了正在进行的大规模 `gs_dump` 数据迁移任务。
- 制定新的数据迁移方案：改为在业务低峰期进行，并使用 `gs_dump` 的 `-F d`（目录格式）配合 `-j` 参数进行并行导出，同时与网络团队协调，在迁移期间启用 QoS 策略，限制迁移任务的最大带宽，为数据库同步流量预留保障带宽。
- 在数据库层面，临时将受影响的业务连接的 `synchronous_commit` 参数通过 `SET LOCAL` 调整为 `remote_write`，以降低对网络抖动的敏感性（需评估数据一致性要求）。
