# 分布式GaussDB集群因少数派DN磁盘故障导致服务降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `replication_num` = `3`
  - `enable_dcf` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A2-RC-02** → **OB-040**: 少数派DN（例如，一个三副本中的1个DN）所在磁盘发生物理故障（如坏道、控制器故障），导致该DN进程无法读写数据文件或WAL日志，进程最终异常退出或心跳检测失败。集群管理器（CM）通过心跳机制检测到该DN节点失联，将其标记为下线。
- **OB-040** → **OB-041**: 在分布式（CN/DN）架构下，当CM检测到少数派DN下线后，由于剩余存活的DN副本数（例如，3副本中下线1个，剩余2个）仍满足多数派（大于N/2），集群不会进入无主状态，但会进入降级运行状态。然而，如果业务查询恰好需要访问故障DN上的数据分片，CN节点将无法连接到该DN，导致相关查询全部失败。从集群整体服务能力的角度看，部分数据分片不可访问，集群服务能力受损，可视为进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示GaussDB集群状态为“Degraded”（降级）。部分业务应用报错，提示连接到数据库失败或查询超时。通过gsql连接CN节点执行简单查询，发现涉及特定数据范围的查询均报错“connection to DN failed”，而其他查询正常。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到任一CN节点，使用gsql连接数据库，首先查询集群状态视图。

**观察到的现象**: OB-040

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status, build_info FROM pgxc_node;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.gs_total_memory_detail;"
```

```sql
ssh 故障DN主机IP "cm_ctl query -Cvid"
```

```sql
ssh 故障DN主机IP "df -h /gaussdb/data"
```

```sql
ssh 故障DN主机IP "dmesg | tail -50"
```

```sql
ssh 故障DN主机IP "ls -la /gaussdb/data/db1/pg_log/ | tail -5"
```

```sql
cat /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -E "FATAL|PANIC|ERROR.*disk|I/O" | tail -20
```

**关键发现**: 1. 查询pgxc_node视图显示，其中一个DN（假设为dn_6003）状态为“Down”。2. 通过cm_ctl在故障DN主机上查询，确认CM已将该DN标记为“Unavailable”。3. 检查故障DN主机的磁盘挂载点，发现`/gaussdb/data`所在磁盘的`df`命令卡住无响应。4. 查看系统日志（dmesg），发现大量关于该磁盘的I/O错误和超时报告，如“I/O error, dev sdb, sector xxxxx”。5. 查看该DN的数据库日志（pg_log），在故障时间点附近有大量“could not read block xxx of relation yyy: read only 0 of 8192 bytes”和“FATAL: could not open file "pg_xact/xxxx": Input/output error”错误，随后进程退出。

**考虑的假设**: A2-RC-03, A1-RC-03
**排除的假设**: A2-RC-03（少数派DN网络中断）：检查了网络连通性（ping, ssh），故障DN主机网络可达，且CM心跳丢失前无网络丢包告警。DN日志中的错误是明确的磁盘I/O错误，而非网络连接超时。, A1-RC-03（存储介质硬件故障致多数派故障）：当前只有1个DN（少数派）出现故障，其余DN副本均运行正常，不满足“多数派”条件。集群整体仍能响应大部分查询，只是部分数据分片不可用，符合少数派故障特征。

### 根因确认 [T+25m]

综合系统日志和数据库日志的证据，确认根本原因是少数派DN（dn_6003）所在物理磁盘发生硬件故障，导致I/O操作失败，DN进程崩溃。CM检测到该DN下线，集群进入降级运行状态。由于数据采用3副本，剩余2个副本仍可提供服务，但所有需要访问故障DN上数据分片的查询都会失败，导致集群部分服务不可用。

**确认根因**: A2-RC-02
**证据**: 1. 操作系统dmesg日志显示磁盘设备(sdb)报告I/O错误和坏扇区。2. 数据库pg_log日志在进程退出前记录了明确的文件读取失败和I/O错误。3. CM状态确认该DN为“Unavailable”。4. 故障表现为单个DN失效，符合少数派故障场景。

### 修复措施

1. 紧急处理：联系基础设施团队更换故障磁盘。2. 数据恢复：由于是3副本，数据未丢失。在更换磁盘后，通过CM工具将故障DN节点重新加入集群，触发数据自动从健康副本同步（Rebuild）。使用`cm_ctl start -n dn_6003`启动DN，并使用`cm_ctl query -Cvid`监控同步进度。3. 验证：待DN同步完成，状态恢复为“Normal”后，验证之前报错的业务查询是否恢复正常。

**修复操作**:

- 联系硬件运维更换故障磁盘。
- 磁盘更换并格式化后，清理原数据目录：`rm -rf /gaussdb/data/db1/*` (谨慎操作，确保有备份)。
- 使用CM命令重新初始化和启动该DN节点：`cm_ctl start -n dn_6003`。
- 监控数据同步：`cm_ctl query -Cvid` 观察同步流进度。
- 同步完成后，在CN节点执行全面业务验证。
