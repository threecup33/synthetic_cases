# 容灾倒换演练失败：备集群数据滞后致磁盘满与接管拒绝

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/archive/%f`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-03** → **OB-037**: 备集群数据未追齐主集群，意味着备集群的WAL回放点（replay_lsn）落后于主集群的发送点（sent_lsn），主集群的WAL日志无法被归档进程及时清理，因为归档进程需要等待备集群确认已接收并应用。当备集群落后过多，主集群的WAL日志持续堆积，可能导致归档命令因等待超时或资源不足而执行失败。
- **OB-037** → **OB-025**: 归档命令执行失败，导致主集群产生的WAL日志文件无法被成功归档并删除。WAL日志文件在pg_xlog目录下持续累积，无法被回收，导致WAL目录占用空间持续异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘上，其大小异常增长会直接占用数据盘空间。当WAL日志文件累积到一定程度，会使得整个数据分区的磁盘使用率迅速上升并超过预设的告警阈值（如85%）。
- **OB-024** → **OB-055**: 当主集群数据盘使用率过高（例如超过95%），触发紧急只读模式或影响WAL写入稳定性。在计划内的容灾倒换演练中，CM（Cluster Manager）尝试将备集群提升为主时，备集群会进行健康检查。如果检测到主集群（即将变为备集群）的磁盘空间严重不足，备集群可能出于数据安全考虑，拒绝接管主角色，以防止将自身置于一个不稳定的存储环境中。
- **OB-055** → **OB-034**: 备DN拒绝接管，导致主备角色无法正常切换。主集群继续承担写压力，而备集群由于数据未追齐，其回放进程（walreceiver/walwriter）需要处理与主集群之间巨大的WAL差距，回放速度跟不上主库的WAL生成速度，导致sent_lsn与replay_lsn之间的差值（复制延迟）持续升高，无法收敛。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034
- 排除证据: DBA通过gsql连接主备集群，分别查询`pg_stat_get_wal_senders()`和`pg_stat_get_wal_receiver()`视图，发现WAL sender和receiver进程状态均为`streaming`，`sent_lsn`和`replay_lsn`仍在持续变化，只是差值在拉大。同时，使用`ping`和`traceroute`命令测试主备集群节点间的网络连通性和延迟，结果均正常。`gs_ctl query -D <data_dir>`也显示复制连接建立成功。这些证据表明网络链路是通的，数据仍在同步，只是速度跟不上，因此排除了网络中断的根因。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产集群（主集群）与容灾集群（备集群）之间的复制延迟持续升高，已超过30分钟，延迟量从几分钟增长到数小时。告警级别从Warning升级为Critical。

**观察到的现象**: OB-034

### 排查过程 [T+15m]

DBA首先登录主集群的CN节点，检查复制状态和集群健康度。初步怀疑是网络问题导致同步变慢。

**观察到的现象**: OB-034, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.gs_stat_replication;"
```

```sql
ping -c 10 <standby_dn_ip>
```

```sql
cm_ctl query -Cvid
```

**关键发现**: WAL发送进程状态正常，`sent_lsn`持续增长，但`replay_lsn`增长极其缓慢。网络ping测试无丢包，延迟正常。CM查询显示所有DN节点状态为Normal，但主备DN间的同步状态为`Potential`。同时，注意到另一个告警：主集群某DN数据盘使用率已达92%。

**考虑的假设**: A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-01 (通过上述网络和进程状态检查排除)

### 根因确认 [T+45m]

深入调查磁盘空间告警和复制延迟的关联。检查WAL归档和目录情况，并尝试模拟容灾倒换命令，观察备集群反应。

**执行的命令**:

```sql
ssh <primary_dn_host> "df -h /gaussdb/data; du -sh /gaussdb/data/pg_xlog"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour';"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E '(archive|ERROR|FATAL)'
```

```sql
cm_ctl switchover -n <standby_node_name> -D <primary_data_dir> --time-out=300
```

**关键发现**: 主DN数据盘使用率95%，其中pg_xlog目录占用超过300GB。`pg_stat_archiver`显示最近1小时有大量`FAILED`的归档尝试，原因为`archive command failed with exit code 1`。日志显示归档命令因备份目录空间不足而失败。执行`cm_ctl switchover`命令后，命令超时失败，备集群日志显示`"reject to be primary because the potential primary disk usage is too high(95% > threshold 90%)"`。最终确认，根本原因是备集群回放能力不足，长期落后于主集群，导致主集群WAL堆积、归档失败、磁盘写满，进而触发备集群在倒换时因健康检查不通过而拒绝接管，使得复制延迟问题持续且恶化。

**确认根因**: A5-RC-03
**证据**: 1. 备集群`replay_lsn`长期大幅落后于主集群`sent_lsn`，差距达数百GB。2. 主集群因WAL无法归档导致pg_xlog目录膨胀，数据盘使用率超95%。3. 执行倒换命令时，备集群明确日志显示因主集群（原主）磁盘使用率过高而拒绝接管。4. 排除网络问题后，问题指向备集群数据同步能力本身。

### 修复措施

采取紧急措施释放主集群空间并加速备集群追平数据，然后重新执行倒换。

**修复操作**:

- 紧急清理主集群备份目录过期文件，释放归档空间。
- 手动执行成功归档：`gs_ctl archive -D /gaussdb/data`。
- 在备集群上，临时调整`recovery_min_apply_delay`为0，并检查是否有长时间运行的查询阻塞回放，必要时kill。
- 监控备集群`replay_lsn`追赶进度，待延迟缩小至可接受范围且主集群磁盘使用率下降后。
- 重新执行`cm_ctl switchover`命令，倒换成功。
- 事后优化：评估备集群硬件配置（特别是I/O），优化归档策略与监控，设置更严格的磁盘空间预警线。
