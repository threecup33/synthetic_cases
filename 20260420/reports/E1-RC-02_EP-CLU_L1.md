# 备库磁盘I/O瓶颈导致复制延迟超限，触发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `recovery_max_apply_lag` = `10GB`
  - `synchronous_standby_names` = `*`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库存储磁盘I/O性能严重不足，导致WAL日志回放（apply）速度远低于主库WAL发送速度，主备间的LSN差距持续拉大，复制延迟不断升高。
- **OB-034** → **OB-041**: 当复制延迟超过集群配置的`recovery_max_apply_lag`阈值时，集群管理器（CM）判定备库状态异常，无法作为有效副本参与多数派投票，导致整个集群因达不到多数派共识而进入不可用状态，拒绝所有读写请求。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，显示集群状态为“不可用”。应用端反馈所有数据库连接均失败，业务中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录任一节点，使用cm_ctl工具检查集群状态，发现集群状态为Unavailable。进一步查询主备同步状态。

**观察到的现象**: OB-034

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_current_wal_lsn();"
```

**关键发现**: cm_ctl显示集群状态为Unavailable，原因为“同步备库状态异常”。pg_stat_replication视图显示，两个备库的`replay_lag`均非常大（超过1小时），且`replay_lsn`远落后于主库的当前LSN。

**考虑的假设**: E1-RC-01, E1-RC-03, E1-RC-02
**排除的假设**: E1-RC-01：检查主备节点间网络带宽使用率（通过sar -n DEV）和延迟（ping），均在正常范围内，排除网络带宽问题。, E1-RC-03：查询`pg_stat_activity`和`pg_stat_statements`，未发现长时间运行的大事务，WAL生成速率平稳，排除大事务导致WAL突增。

### 根因确认 [T+15m]

深入排查备库节点，定位I/O瓶颈。

**确认根因**: E1-RC-02
**证据**: 登录到两个备库节点，使用`iostat -x 1`命令观察磁盘I/O。发现存放数据目录的磁盘（例如`/dev/sdb`）的`%util`持续接近100%，`await`（平均I/O等待时间）高达数百毫秒。同时，在备库上执行`gsql -c 'SELECT pg_stat_get_wal_receiver()'`并结合`dbe_perf.wait_events`视图，观察到大量`WALWrite`和`DataFileRead`等待事件。这表明备库的磁盘I/O能力是瓶颈，无法及时消化主库发送过来的WAL日志进行回放，导致apply lag持续增长并最终触发集群不可用。

### 修复措施

临时规避后，制定长期优化方案。

**修复操作**:

- 紧急操作：在确保业务可接受短暂中断后，通过cm_ctl临时调大`recovery_max_apply_lag`参数（例如从10GB调整为50GB），并重启CM服务，使集群恢复可用状态，恢复业务。
- 根本解决：1. 联系基础设施团队，排查备库节点磁盘硬件（如更换为更高性能的SSD）。2. 优化数据库I/O相关参数，如调整`wal_receiver_buffer_size`、`shared_buffers`等。3. 在业务低峰期，考虑使用gs_basebackup重建备库，以消除可能的存储碎片影响。
