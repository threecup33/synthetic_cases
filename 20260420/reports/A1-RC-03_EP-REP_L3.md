# 分布式GaussDB集群因存储坏块导致DN异常退出及集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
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
  - `max_process_memory` = `32GB`
  - `wal_log_backup_count` = `16`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-03** → **OB-031**: 存储介质（如SSD）出现坏块或性能严重退化，导致读取/写入数据页时I/O延迟急剧增加，表现为await指标飙升。
- **OB-031** → **OB-056**: DN进程在尝试读取损坏的数据页（如WAL日志文件或数据文件）时，因I/O超时或底层文件系统返回错误，导致进程崩溃或主动退出。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳检测无法联系到该DN节点，连续超时后判定该DN下线。
- **OB-040** → **OB-041**: 在分布式部署中，一个DN下线导致其所在分片的数据不可用。由于该分片的数据副本（备DN）也因同样硬件问题无法启动或接管，导致整个分片数据服务中断，集群进入不可用状态。
- **OB-041** → **OB-034**: 集群进入不可用状态后，主DN无法向故障分片的备DN发送WAL日志，导致该分片的复制延迟无限增长（sent_lsn停滞）。监控系统基于所有分片的最大延迟进行告警，因此触发主备复制延迟持续升高的告警。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查DN进程退出前的系统日志（`/var/log/messages`）和GaussDB日志（`pg_log`），未发现OOM Killer记录或内存不足的告警。同时，查询`dbe_perf.session_memory`和`dbe_perf.memory_node_detail`历史视图，显示故障前DN内存使用率平稳，未达到`max_process_memory`上限。排除了内存突增导致进程退出的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主备复制延迟持续升高，且延迟值已超过30分钟。告警对象为整个集群。同时，业务侧反馈部分分片查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录到集群管理节点，首先检查集群状态和复制延迟详情。

**观察到的现象**: OB-041, OB-034, OB-035

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 25308 -d postgres -c "SELECT node_name, replay_lag FROM pg_stat_replication;"
```

**关键发现**: `cm_ctl query`显示集群状态为`Unavailable`。`pg_stat_get_wal_senders`视图显示，发送到其中一个备DN（dn_6002_6003）的`sent_lsn`长时间未推进，状态为`startup`。`pg_stat_replication`显示该备库的`replay_lag`极大。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-03
**排除的假设**: A1-RC-02：通过`ping`和`cm_ctl check_heartbeat`命令检查，网络连通性正常，排除网络分区。

### 排查过程 [T+15m]

聚焦于异常备DN（dn_6002_6003）所在的主机，检查DN进程状态和日志。同时，考虑内存问题的可能性并进行排查。

**观察到的现象**: OB-056

**执行的命令**:

```sql
ssh dn2_host "ps aux | grep gaussdb"
```

```sql
ssh dn2_host "tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log"
```

```sql
ssh dn2_host "grep -i 'oom\|killed' /var/log/messages"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.memory_node_detail WHERE node_name='dn_6002_6003' ORDER BY memorytype; -- 查询历史快照"
```

**关键发现**: 目标主机上未发现DN进程（`gaussdb`）。日志最后几行显示多次"could not read from log segment ... read only 0 of 8192 bytes"和"PANIC: could not locate a valid checkpoint record"错误后进程终止。系统日志无OOM记录。内存历史视图显示使用量正常。

**考虑的假设**: A1-RC-01
**排除的假设**: A1-RC-01：如上所述，无OOM证据，内存历史使用平稳，排除内存突增。

### 根因确认 [T+25m]

怀疑存储问题。检查该主机的磁盘健康状况和I/O性能历史。尝试手动启动备DN失败，错误指向特定文件。

**执行的命令**:

```sql
ssh dn2_host "smartctl -a /dev/sdb"
```

```sql
ssh dn2_host "iostat -x 1 5"
```

```sql
ssh dn2_host "cd /gaussdb/data/dn1 && gs_ctl start -D . -M standby"
```

**确认根因**: A1-RC-03
**证据**: `smartctl`输出显示磁盘`/dev/sdb`的`Reallocated_Sector_Ct`（重映射扇区计数）和`Current_Pending_Sector`（当前待处理扇区）数值异常高，表明存在大量坏块。`iostat`显示该磁盘的`await`指标持续在数百毫秒。手动启动DN时，日志再次报出读取特定WAL文件失败，该文件路径正好位于`/dev/sdb`分区上。综合判断为存储介质硬件故障导致数据文件损坏，进而引发DN进程崩溃。

### 修复措施

由于是硬件故障，需要更换磁盘并重建数据。

**修复操作**:

- 1. 联系基础设施团队更换故障磁盘`/dev/sdb`。
- 2. 使用`gs_basebackup`从该分片的主DN（位于其他主机）拉取全量数据，在新磁盘上重建备DN实例。
- 3. 修改`pg_hba.conf`和复制配置，将新备DN加入集群。
- 4. 启动新备DN，通过CM命令`cm_ctl set --run --node-id=xx`将其设置为备机，观察复制同步状态。
- 5. 验证集群状态恢复为`Normal`，复制延迟消除。
