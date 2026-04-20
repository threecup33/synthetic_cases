# 存储坏块导致DN进程崩溃引发集群复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_connections` = `500`
  - `shared_buffers` = `32GB`
  - `wal_level` = `hot_standby`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: 存储介质出现物理坏块，当数据库进程（DN）尝试读取或写入该损坏的数据页时，会触发I/O错误，导致进程因无法处理该错误而异常崩溃退出。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳机制检测到该DN节点不再响应，CM会将其状态标记为下线（Down），并更新集群状态视图。
- **OB-040** → **OB-034**: 在分布式主备架构中，一个DN下线意味着该数据分片的主节点不可用。备DN无法从已下线的主DN接收新的WAL日志，导致该分片的复制流中断，备库上该分片的回放位置（replay_lsn）停滞不前，与主库（若主库在其他节点重建）或理想状态之间的差距持续增大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群整体复制延迟持续升高，且无下降趋势。通过gsql连接CN查询`dbe_perf.global_replication_stat`视图，确认多个数据分片（DN）的`replay_lag`字段值不断增长。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

首先检查网络和主DN负载。使用cm_ctl查询集群状态，发现一个DN（假设为dn_6001）状态异常。

**观察到的现象**: OB-040

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_replication_stat WHERE replay_lag > '1 min';"
```

```sql
gsql -d postgres -c "SELECT node_name, node_type, status FROM pgxc_node;"
```

**关键发现**: `cm_ctl query`结果显示dn_6001状态为`Down`。`pgxc_node`视图中该节点状态也为`down`。其他DN主备状态正常，网络连通性测试（ping）正常。初步怀疑是单个DN故障。

**考虑的假设**: A1-RC-02, A1-RC-05
**排除的假设**: A1-RC-02：网络分区致多数派DN失联。证据：其他节点间网络通信正常，且仅单个DN失联，不符合多数派特征。, A1-RC-05：DN进程内存泄漏累积。证据：登录dn_6001所在主机，检查系统日志/var/log/messages和GaussDB日志pg_log/，未发现OOM（OB-019）或内存持续增长的相关记录。

### 根因确认 [T+20m]

登录dn_6001所在物理服务器进行深入排查。检查GaussDB数据库进程和操作系统日志。

**执行的命令**:

```sql
ssh root@host_dn6001 "tail -100 /var/log/messages"
```

```sql
ssh root@host_dn6001 "find /gaussdb/data/dn1/pg_log -name '*.log' -exec tail -50 {} \;"
```

```sql
ssh root@host_dn6001 "smartctl -a /dev/sdb"
```

**确认根因**: A1-RC-03
**证据**: 1. 操作系统日志/var/log/messages显示在告警时间点附近，有内核报错`blk_update_request: I/O error`，指向数据库数据盘/dev/sdb。2. GaussDB的pg_log日志中有进程崩溃记录，显示尝试读取某个特定数据文件时发生致命错误。3. 使用smartctl检查磁盘/dev/sdb的SMART属性，发现`Reallocated_Sector_Ct`（重映射扇区计数）和`Current_Pending_Sector`（当前待处理扇区）数值很高，且`UDMA_CRC_Error_Count`增加，明确指示磁盘存在物理坏块和硬件故障。

### 修复措施

由于是硬件故障，需要更换磁盘并恢复数据。

**修复操作**:

- 1. 通过CM将故障dn_6001节点状态强制设置为`Unavailable`，防止自动拉起尝试访问坏盘。
- 2. 协调硬件团队更换故障磁盘/dev/sdb。
- 3. 使用gs_basebackup从该分片正常的备DN（dn_6002）拉取全量数据，在新磁盘上重建dn_6001实例。
- 4. 重建完成后，通过cm_ctl将dn_6001重新加入集群，并设置为备DN角色，启动数据同步。
- 5. 监控复制延迟，确认延迟逐渐消除，集群状态恢复正常。
