# 分布式GaussDB集群因磁盘坏块导致DN进程崩溃，集群降级并引发备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_checksums` = `on`
  - `enable_dcf` = `on`
  - `cluster_name` = `gauss_cluster`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-01** → **OB-048**: 存储介质（如磁盘）的物理损坏导致数据页内容错误，当数据库进程读取该页时，计算出的checksum值与页头存储的checksum值不匹配，触发校验失败错误。
- **OB-048** → **OB-056**: 当数据库进程（如DN进程）在读取数据页时遇到checksum校验失败，会认为数据文件已损坏，出于数据安全考虑，进程会主动崩溃退出，以避免使用损坏的数据。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控各DN进程状态。当DN进程异常退出后，CM无法收到其心跳，在连续超时后，CM会判定该DN节点已下线。
- **OB-040** → **OB-043**: 在分布式集群中，若一个DN节点被CM判定下线，但集群中其他多数派DN节点仍健康，集群会进入降级运行状态，即该故障DN负责的数据分片暂时不可用，但其他分片仍可提供服务。
- **OB-043** → **OB-050**: 备份工具（如gs_basebackup）在发起备份时，需要连接到所有DN节点获取数据。当集群处于降级状态时，备份进程无法连接到已下线的故障DN节点，导致备份流程中断，进程以非0退出码（如连接失败错误）退出。

## 误导假设

### 假设 1: D2-RC-02 — 脑裂致主备数据分叉

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 通过查询CM日志（`cm_ctl query -Cv`）和集群状态（`cm_ctl query`），确认集群中仅有一个DN节点（dn_6001）下线，其他节点（包括主DN和备DN）状态正常且角色明确，未出现两个节点同时认为自己是主节点的情况。同时，检查备库回放状态（`gsql -d postgres -p 端口 -c "select * from pg_stat_get_wal_receiver();"`），显示备库回放LSN持续前进，与主库无长时间分叉。排除了因网络分区导致脑裂，进而引发数据分叉的可能性。

## 诊断过程

### 告警触发 [T+0m]

夜间例行全量备份任务失败告警。运维平台显示备份作业（使用gs_basebackup）退出码为1，日志提示“connection to server at \"dn_6001\" (192.168.1.101), port 40000 failed: Connection refused”。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

首先检查集群整体状态和故障节点。

**观察到的现象**: OB-043, OB-040, OB-056, OB-048

**执行的命令**:

```sql
cm_ctl query
```

```sql
cm_ctl query -Cv
```

```sql
ssh 192.168.1.101 'ps aux | grep gaussdb'
```

```sql
ssh 192.168.1.101 'tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log'
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为“Degraded”，节点dn_6001状态为“Down”。2. `cm_ctl query -Cv` 显示其他节点（dn_6002, dn_6003）状态为“Normal”，角色分别为Primary和Standby，未发现角色冲突。3. 故障节点dn_6001上无gaussdb进程运行。4. 故障节点DN日志末尾显示大量类似错误："FATAL:  invalid page in block 12345 of relation base/16384/54321" 和 "checksum verification failed"，随后进程退出。

**考虑的假设**: D2-RC-01, D2-RC-02
**排除的假设**: D2-RC-02：初步看到DN下线和集群降级，怀疑过脑裂。但检查CM详细视图和备库回放状态后，确认只有单节点故障，无多主竞争，排除了脑裂。

### 根因确认 [T+25m]

深入分析故障节点日志，并检查硬件状态。

**确认根因**: D2-RC-01
**证据**: 1. 故障DN日志中反复出现的“checksum verification failed”错误码和具体数据页（block）信息，直接指向数据页损坏。2. 登录故障节点，尝试使用gsql连接本地实例失败，提示数据文件错误。3. 使用操作系统命令检查磁盘SMART状态（`smartctl -a /dev/sdb`），发现磁盘介质有“Reallocated_Sector_Ct”和“Current_Pending_Sector”计数异常升高，确认存在物理坏块。数据文件恰好位于这块故障磁盘上。

### 修复措施

隔离故障磁盘，通过健康节点重建故障DN。

**修复操作**:

- 1. 通过CM将故障节点dn_6001从集群中移除（`cm_ctl set --param --agent --node=192.168.1.101 --key=--disable-all`）。
- 2. 更换故障服务器磁盘。
- 3. 在新磁盘上初始化数据目录，并作为新备DN通过CM工具（`gs_ctl build`）从当前主DN（dn_6002）进行全量重建。
- 4. 重建完成后，将新DN重新加入集群（`cm_ctl set --param --agent --node=192.168.1.101 --key=--enable-all`），集群恢复“Normal”状态。
- 5. 验证备份任务可正常执行。
