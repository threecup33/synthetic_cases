# 网络分区引发脑裂，导致主备数据分叉并触发数据页checksum校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-02_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-02 — 脑裂致主备数据分叉 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_replicate_buffer_size` = `16MB`
  - `enable_data_replicate` = `on`
  - `enable_force_promote` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-02 | RC | 脑裂致主备数据分叉 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-02** → **OB-045**: 网络分区导致主备DN之间、以及DN与CM之间通信中断，CM无法感知主DN存活，备DN因网络隔离也无法与主DN建立有效连接，触发选主流程。但由于网络分区，CM无法在分区内达成多数派共识，导致选主流程无法完成，集群进入无主状态。
- **OB-045** → **OB-048**: 在无主状态下，原主DN和备DN均认为自己是主节点，并开始独立接受写请求。当网络恢复，集群重新建立连接并尝试同步时，发现两个节点在相同数据页位置（LSN）上存储了不同的数据内容，导致后续读取或校验时计算出的checksum值与页头存储的checksum值不匹配，触发checksum校验失败告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示DN1节点出现数据页checksum校验失败错误。同时，应用侧报告部分查询返回数据不一致或报错。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA登录故障节点DN1，检查数据库日志（pg_log/），发现大量"invalid page in block"和"checksum verification failed"错误。尝试使用gsql连接集群CN节点，执行简单查询以确认集群状态。

**观察到的现象**: OB-039, OB-040, OB-045

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_catalog.gs_global_config;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status, synchronous_standby_names FROM pg_catalog.pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: CN节点可以连接，但cm_ctl查询显示集群状态异常，部分DN状态显示为"Unknown"。进一步查询dbe_perf.global_replication_stat发现，DN1与DN2、DN3之间的复制连接状态反复断开和重连。检查系统日志（/var/log/messages）发现，在故障发生时间段，网络交换机有端口闪断的记录。

**考虑的假设**: D2-RC-01, D2-RC-02, D2-RC-04
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）：检查磁盘SMART信息（smartctl -a /dev/sdX）和文件系统（xfs_repair -n），未发现硬件错误或坏道。, D2-RC-04（存储层静默错误）：数据页checksum错误集中在特定时间点后写入的页，且涉及多个不连续的数据文件，不符合静默错误的典型随机分布特征。

### 根因确认 [T+45m]

通过分析CM（Cluster Manager）日志和数据库WAL日志的时间线，还原故障时间线。发现网络闪断期间，DN1（原主）与CM及另外两个DN失联超过选举超时时间。CM尝试发起新选举但失败。网络恢复后，DN1和DN2都持有‘Primary’时间线分支，并写入了不同的数据。

**确认根因**: D2-RC-02
**证据**: 1. CM日志显示在故障期间出现‘can not get majority nodes’和‘election timeout’错误，确认进入无主状态（OB-045）。2. 对比DN1和DN2的pg_control文件及WAL历史文件（pg_xlog/或pg_wal/目录下的.history文件），发现两者在故障时间点后产生了分叉的时间线ID（Timeline ID）。3. 使用gs_ctl工具检查时间线：`gs_ctl timeline -D /gaussdb/data/dn1` 和 `gs_ctl timeline -D /gaussdb/data/dn2`，确认存在分叉。这直接证明了脑裂的发生，并导致了后续数据不一致和checksum校验失败。

### 修复措施

由于发生了数据分叉，需要根据业务重要性选择一条时间线作为正确数据源，重建受损节点。

**修复操作**:

- 1. 停止所有业务，冻结集群。使用cm_ctl stop停止所有节点。
- 2. 基于业务确认，选择数据更完整或更重要的DN1时间线作为基准。
- 3. 在DN2和DN3节点，清理数据目录，使用gs_basebackup从DN1重新构建备库：`gs_basebackup -D /gaussdb/data/dn2 -h <DN1_IP> -p <DN1_PORT> -U replica -c fast`。
- 4. 修改CM配置文件，适当调大`etcd_heartbeat_interval`和`etcd_election_timeout`，以增强对短暂网络抖动的容忍度。
- 5. 重新启动集群：`cm_ctl start`。启动后验证主备数据一致性。
- 6. 联系网络团队排查并修复底层网络交换机的端口不稳定问题。
