# 分布式GaussDB集群因少数派DN磁盘故障引发级联降级至不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 9
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `dn_replication_num` = `3`
  - `enable_thread_pool` = `on`
  - `wal_log_hints` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: DN数据目录所在磁盘发生物理故障（如坏道），导致进程在尝试读写数据文件或WAL日志时遭遇I/O错误，进程因无法继续运行而崩溃退出。
- **OB-056** → **OB-039**: 故障DN进程退出后，集群管理器（CM）无法通过心跳机制检测到该DN的存活状态，导致连续多次心跳探测失败，记录为心跳超时。
- **OB-039** → **OB-040**: CM根据配置的心跳超时阈值和连续失败次数，判定该DN节点已不可用，将其状态标记为下线，并触发集群状态重新评估。
- **OB-040** → **OB-043**: 由于是少数派DN故障（例如3副本中的1个），集群仍满足多数派存活条件，CM将集群状态切换为降级运行，允许读写操作继续在存活的DN上进行。
- **OB-043** → **OB-041**: 在降级运行状态下，业务负载持续访问，触发了另一个存活的DN（与故障DN同分片）因资源压力或连锁反应也发生异常，导致该分片的可用副本数低于多数派要求，整个集群因此进入不可用状态。

## 误导假设

### 假设 1: A2-RC-03 — 少数派DN网络中断

- 支持该假设的 OB: OB-039, OB-040, OB-043
- 排除证据: 通过登录故障DN所在物理主机，使用 `ping` 和 `ss -tlnp` 命令检查，发现网络连通性正常，CM Agent端口监听正常。但使用 `dmesg` 和 `smartctl -a /dev/sdX` 命令检查系统日志和磁盘健康状态，发现大量磁盘I/O错误日志和SMART告警（如 `Current_Pending_Sector` 计数激增），确认是磁盘硬件故障而非网络问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过CM管理界面查看，发现集群状态显示为“不可用（Unavailable）”，所有业务连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过CM命令查看集群详细状态，发现一个分片（shard）的两个DN状态异常。初步怀疑是网络分区或少数派节点故障。

**观察到的现象**: OB-043, OB-040, OB-039, OB-004

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

```sql
gsql -d postgres -p 25308 -c "select * from pg_stat_get_wal_senders();"
```

**关键发现**: `cm_ctl query -Cvid` 显示集群处于“Degraded”降级状态，且分片Group1的DN3状态为“Down”。进一步查询CM日志（`/var/log/cm/cm_agent.log`），发现大量关于DN3心跳超时的记录。同时，业务端反馈在集群状态变为“不可用”前几分钟，部分查询已出现超时（OB-004）。

**考虑的假设**: A2-RC-02, A2-RC-03
**排除的假设**: A2-RC-03 (通过后续主机登录和磁盘检查排除)

### 根因确认 [T+25m]

DBA登录故障DN3所在主机进行深入排查。首先检查进程，发现gaussdb进程已不存在。检查数据库日志发现进程退出前有致命I/O错误。进而检查操作系统日志和磁盘硬件状态，确认根本原因。

**确认根因**: A2-RC-02
**证据**: 1. 检查数据库日志（`/gaussdb/data/dn3/pg_log/postgresql-*.log`），发现错误：`FATAL: could not write to file "pg_xlog/...": Input/output error`。2. 检查操作系统日志（`/var/log/messages`），发现对应时间点有内核报错：`sd 0:0:1:0: [sdb] Unhandled error code` 和 `Buffer I/O error on device sdb`。3. 使用 `smartctl -a /dev/sdb` 检查磁盘，SMART属性 `Reallocated_Sector_Ct` 和 `Current_Pending_Sector` 值严重超标，表明磁盘存在大量坏道，已发生物理故障。

### 修复措施

由于是少数派副本故障，且集群已进入不可用状态，采取紧急恢复措施。

**修复操作**:

- 1. 联系基础设施团队，隔离并更换故障磁盘。
- 2. 在CM管理界面，将故障DN3节点标记为强制下线（`cm_ctl set --mode --node -D`），防止其干扰集群。
- 3. 从健康的同分片DN（如DN1）使用 `gs_basebackup` 工具，在新的磁盘上重建DN3实例。
- 4. 使用 `cm_ctl start -n` 命令启动重建后的DN3，并观察其数据同步状态。
- 5. 待DN3同步完成，集群状态自动恢复为“Normal”。验证业务连接和查询功能正常。
