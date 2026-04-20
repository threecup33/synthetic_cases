# 网络抖动引发脑裂，最终导致数据页checksum校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-02_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-02 — 脑裂致主备数据分叉 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `enable_data_replicate` = `on`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5433 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-02 | RC | 脑裂致主备数据分叉 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-02** → **OB-045**: 网络分区导致主备节点间心跳中断，CM（Cluster Manager）无法判断主节点状态，触发选主流程。但由于网络不稳定，选主过程超时或失败，导致集群在一段时间内没有有效的主节点，形成无主状态。
- **OB-045** → **OB-041**: 集群处于无主状态时，客户端无法连接到有效的主节点进行读写操作，CM也无法协调集群状态，导致整个集群对外表现为不可用，所有业务请求失败。
- **OB-041** → **OB-048**: 在集群不可用期间，网络分区恢复，但原主节点和备节点都曾尝试以主节点身份运行并接受写入，导致数据分叉。当集群最终恢复并强制同步时，从旧主或旧备回流的WAL日志中包含了对同一数据页的不同修改，这些修改在应用时破坏了数据页的一致性，触发了数据页checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

数据库巡检脚本报告在备节点（Standby）上执行 `gs_check -U omm -i CheckDataIntegrity` 时，发现多个数据页的checksum校验失败（OB-048）。同时，监控系统显示集群状态异常。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

登录故障备节点，首先检查集群状态和日志，试图定位数据损坏发生的时间点和原因。

**观察到的现象**: OB-039, OB-040, OB-045

**执行的命令**:

```sql
source /home/omm/.bashrc
```

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log | grep -E "ERROR|FATAL|PANIC|checksum"
```

```sql
gsql -p 5432 -d postgres -c "SELECT timeline_id, redo_start_lsn, redo_start_tli, redo_done_time FROM pg_stat_get_wal_receiver();"
```

**关键发现**: 1. `cm_ctl query` 显示当前集群状态为 `Normal`，但查询历史告警日志（`cm_ctl view --alarm`）发现约2小时前有 `CMServer primary-standby switchover` 和 `DN instance status is unknown` 的告警。
2. 数据库日志（pg_log）中，在告警时间段内存在大量 `could not receive data from client: Connection timed out` 和 `connection to server at \"192.168.1.10\", port 5432 failed: timeout expired` 的错误，随后出现 `the connetion between the master and standby is abnormal` 和 `failed to connect to cm_server`。之后有 `Starting promote secondary server` 的日志。
3. `pg_stat_get_wal_receiver` 视图显示当前备库的timeline_id比主库的timeline_id大1，表明发生过时间线切换。

**考虑的假设**: D2-RC-01, D2-RC-02, D2-RC-04
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）：检查磁盘SMART信息（`smartctl -a /dev/sdb`）和操作系统日志（`dmesg -T`），未发现硬件错误或坏块报告。损坏的数据页集中在特定表，而非随机分布，不符合典型硬件故障特征。, D2-RC-04（存储层静默错误）：环境使用EXT4文件系统，并启用了数据页checksum。静默错误通常独立发生，而本次大量checksum错误在特定时间点后集中出现，且与集群状态异常时间点吻合，相关性更强。

### 根因确认 [T+45m]

深入分析CM和数据库日志，还原故障时间线，确认脑裂是根本原因。

**确认根因**: D2-RC-02
**证据**: 1. 分析CM的`cm_agent`日志（`/home/omm/cm/cm_agent/log/cm_agent-*.log`），发现在T-2h时刻，CM Server与两个DN节点之间的网络连接同时出现超时（`OB-039`），导致CM判断两个DN都失联（`OB-040`）。
2. 由于网络分区，原主节点（192.168.1.10）和原备节点（192.168.1.11）都检测不到对方，都认为自己是唯一存活的节点。原备节点根据配置尝试自我提升（`promote`），日志显示`promote secondary server successfully`。与此同时，原主节点仍在运行并接受少量写入。
3. 约5分钟后网络恢复，CM检测到存在两个“主节点”，触发了仲裁和恢复流程。最终原备节点（新时间线）被选定为新主，原主节点被降级并需要从新主进行全量重建。在重建同步过程中，新主（原备）尝试应用从旧主（原主）流式传输过来的WAL，但这些WAL是基于旧主时间线上的修改，与新主时间线上的数据状态冲突，导致应用时数据页逻辑损坏，从而触发checksum校验失败（`OB-048`）。

### 修复措施

修复损坏数据并加强网络监控。

**修复操作**:

- 1. 在确认业务可接受后，在备节点执行 `gs_ctl build -D /gaussdb/data/dn1 -b full`，从当前主节点进行全量重建，以获取一致的数据副本。
- 2. 重建完成后，验证数据页checksum：`gs_check -U omm -i CheckDataIntegrity`，确认无错误。
- 3. 检查并优化集群网络配置，增加 `replconninfo` 中的 `keepalive` 和 `keepalive_idle` 参数，并配置多路径网络连接以提高冗余。
- 4. 在CM配置中调整 `cmserver_ha_heartbeat_timeout` 和 `cmserver_ha_connect_timeout`，使其对短暂网络抖动更有弹性，同时降低误切换风险。
- 5. 部署网络质量监控，对数据库节点间的心跳网络进行延迟和丢包率告警。
