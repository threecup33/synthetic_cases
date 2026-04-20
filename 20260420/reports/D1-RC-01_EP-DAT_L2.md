# 主备切换后数据页checksum告警，根因为脑裂致数据分叉

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `*`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-01** → **OB-034**: 主备切换过程中，旧主节点未完全停止，仍继续接受写操作并生成WAL日志。由于网络或进程状态异常，新主无法感知旧主存活，导致两个节点同时以主节点身份运行，形成脑裂。旧主生成的WAL日志无法同步到新主，导致从新主视角看，备库（旧主）的复制延迟持续升高。
- **OB-034** → **OB-035**: 当主备复制延迟持续升高且超过一定阈值（如wal_sender_timeout），主库上的WAL sender进程会因长时间无法将WAL发送到备库而超时断开连接，以避免资源浪费和潜在的数据不一致风险。
- **OB-035** → **OB-048**: WAL sender进程断开后，主备复制链路中断。此时，如果旧主节点仍在运行并写入数据，其数据页的修改无法通过WAL流复制机制同步到新主。当运维人员或监控系统在新主节点上执行数据页checksum校验（例如使用gs_check工具或查询pg_stat_database_conflicts）时，会发现部分数据页的checksum值与基于当前WAL流计算出的预期值不匹配，从而报告数据页checksum校验失败。这本质上是由于脑裂导致两个节点数据分叉。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示在主数据库节点（node1）上执行定期数据完整性检查时，发现多个用户表的数据页出现checksum校验失败（OB-048）。告警信息包含具体的表名和块号。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA首先登录告警的主节点（node1），确认数据库服务状态，并检查近期是否有异常操作。使用gsql连接数据库，查询复制状态和近期错误日志。

**观察到的现象**: OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.replication_stat;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E '(ERROR|FATAL|PANIC|sender|receiver)'
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. pg_stat_replication视图显示，到备节点（node2）的WAL sender进程状态为'startup'，但sent_lsn与write_lsn差距巨大且不再增长，复制延迟极高（OB-034）。2. 数据库日志显示约在30分钟前，有连续的"WAL sender process (PID xxxx) terminated with error"和"could not connect to the primary server: connection timeout"日志（OB-035）。3. cm_ctl查询显示当前node1为主，node2为备，但node2的状态显示为“Unknown”。

**考虑的假设**: D1-RC-03, E1-RC-01
**排除的假设**: D1-RC-03（逻辑复制冲突未正确处理）：逻辑复制通常用于跨实例的数据同步，与本例的主备物理复制架构不符。检查pg_replication_slots视图，未配置逻辑复制槽。, E1-RC-01（网络带宽不足致同步延迟）：检查网络监控，主备间网络带宽使用率正常，无丢包。延迟是突然升高并保持，而非随负载波动，不符合带宽不足的特征。

### 根因确认 [T+45m]

DBA尝试直接登录备节点（node2）进行排查，发现无法通过VIP连接。直接登录node2物理机，发现GaussDB进程仍在运行，且通过本地gsql连接显示该节点也认为自己是主库（pg_is_in_recovery()返回f）。检查node2的日志，发现在约30分钟前有一次计划内的主备切换操作（gs_ctl failover），但切换后原主（node1）的进程因资源争用未能完全停止，而是继续运行。两个节点同时接受了一部分应用的写请求，导致数据分叉。当node1尝试向node2同步WAL时，因node2也以主库身份运行而失败，最终导致WAL sender断开。数据页checksum校验失败正是检测到了这种由脑裂引起的数据不一致。

**确认根因**: D1-RC-01
**证据**: 1. 在node2上执行 `gsql -d postgres -p 26000 -c 'SELECT pg_is_in_recovery();'` 返回 f，证实其以主库身份运行。2. 对比node1和node2上关键业务表（如订单表）在切换时间点后的最大ID或最新时间戳，发现两者数据不一致。3. node2的日志中存在 `gs_ctl: failover operation completed successfully` 记录，但紧接着又有新的业务连接和写操作日志，而node1的进程列表显示其postmaster进程仍在运行。

### 修复措施

立即停止业务写入。根据业务重要性选择数据损失较小的节点作为数据源。本例选择以node1的数据为准。1. 强制停止node2上的数据库进程：`gs_ctl stop -D /gaussdb/data/db2 -m immediate`。2. 将node2作为新的备库重新搭建：在node1上清理旧的复制连接，并在node2上使用gs_basebackup从node1拉取全量数据重建。`gs_basebackup -D /gaussdb/data/db2 -h node1 -p 26000 -U repluser -c fast`。3. 修改node2的recovery.conf（或postgresql.auto.conf）指向node1，并启动node2为备库。4. 验证主备复制状态恢复正常后，恢复业务。5. 复盘并优化主备切换流程，确保切换前通过cm_ctl或脚本严格检查并确保旧主进程已完全停止，增加防脑裂超时和仲裁机制。

**修复操作**:

- 停止业务写入
- 强制停止脑裂节点(node2)的数据库进程
- 使用gs_basebackup从选定主节点(node1)重建备库(node2)
- 配置并启动复制，验证数据一致性
- 恢复业务，优化切换流程
