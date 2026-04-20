# 分布式GaussDB因存储坏块导致多DN下线引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `replication_type` = `1 primary, 2 standby`
  - `enable_xlog_replication` = `on`
  - `cluster_name` = `gauss_cluster`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: 存储介质出现物理坏块，当数据库进程（DN）尝试读取或写入损坏的数据页时，会因I/O错误而触发进程崩溃或主动退出，以避免数据进一步损坏。
- **OB-056** → **OB-039**: DN进程异常退出后，其上的CM Agent进程也随之停止，无法响应集群管理器（CM）发出的心跳检测请求，导致CM连续多次收不到该DN的心跳响应。
- **OB-039** → **OB-040**: CM根据心跳检测策略，在连续多个检测周期内未收到DN的心跳响应后，判定该DN节点已故障下线，并更新集群状态视图。
- **OB-040** → **OB-043**: 在分布式集群中，当CM检测到有DN下线时，集群会首先进入降级运行状态，标记该DN为不可用，但允许其他正常DN继续提供服务。
- **OB-043** → **OB-041**: 由于故障的DN数量达到了多数派（例如3副本中的2个），剩余的可用DN副本数已不满足数据一致性和高可用性的最低要求（如Raft/Paxos协议），CM判定集群整体不可用，阻止所有写操作和部分读操作，进入完全不可用状态。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查故障DN节点在崩溃前的系统监控和数据库日志，未发现内存使用率（如top命令显示RES）有异常尖峰。查询`dbe_perf.session_memory`和`dbe_perf.session_memory_detail`视图的历史快照（如有）也未发现异常大内存会话。最重要的是，DN的日志（`pg_log/`）中未记录OOM Killer相关日志或内存不足警告，而是明确记录了数据文件读取错误和I/O失败信息。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示生产GaussDB集群状态为“不可用”。业务应用反馈所有数据库连接失败，写入和查询请求均报错。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录集群管理节点，使用cm_ctl工具检查集群状态。发现集群状态为“Unavailable”，且显示有两个DN（dn_6001, dn_6002）状态为“Down”。初步怀疑是网络或节点故障。

**观察到的现象**: OB-040, OB-043, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

**关键发现**: cm_ctl query显示集群状态为Degraded后迅速变为Unavailable。dn_6001和dn_6002状态为Down，其他节点为Normal。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-03
**排除的假设**: A1-RC-02: 通过`ping`和`ssh`测试，两个故障DN节点的网络连通性正常，且CM Server与所有DN节点网络均通，排除网络分区。

### 排查过程 [T+15m]

分别登录两个故障DN节点，检查GaussDB进程和日志。发现两个DN的gaussdb主进程均已不存在。查看其pg_log目录下的最新日志文件。同时，为了验证内存突增的假设，检查系统日志（/var/log/messages）和数据库日志中是否有OOM记录。

**观察到的现象**: OB-056

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -n 100 /data/gaussdb/data/dn_6001/pg_log/postgresql-*.log
```

```sql
tail -n 100 /data/gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
grep -i 'out of memory' /data/gaussdb/data/dn_6001/pg_log/postgresql-*.log
```

**关键发现**: 两个DN的gaussdb进程均未运行。dn_6001的日志末尾显示“PANIC: could not read block 0 in file "/data/gaussdb/data/dn_6001/base/16384/12345": read only 0 of 8192 bytes”。dn_6002的日志显示类似I/O错误。系统日志和数据库日志中均无OOM记录。这初步指向存储问题，而非内存问题。

**考虑的假设**: A1-RC-01
**排除的假设**: A1-RC-01: 日志中无内存相关错误，系统日志无OOM记录，排除内存突增导致进程被杀的假设。

### 根因确认 [T+30m]

存储I/O错误强烈暗示硬件故障。DBA在操作系统层面使用smartctl工具检查两个故障DN节点所使用的磁盘（假设为/dev/sdb）的健康状态。同时，尝试使用dd命令读取报错文件中提到的具体位置，以确认坏块。

**执行的命令**:

```sql
smartctl -a /dev/sdb
```

```sql
dd if=/data/gaussdb/data/dn_6001/base/16384/12345 of=/dev/null bs=8192 count=1 skip=0 2>&1
```

**确认根因**: A1-RC-03
**证据**: smartctl输出显示磁盘`/dev/sdb`的“Reallocated_Sector_Ct”（重映射扇区计数）和“Current_Pending_Sector”（当前待处理扇区）属性值非常高，且“UDMA_CRC_Error_Count”也在增长，明确表明磁盘存在物理坏块和稳定性问题。dd命令读取特定文件块时确认I/O错误。两个故障DN节点恰好在同一个共享存储或使用了同一批次的故障磁盘上。

### 修复措施

1. 紧急与基础设施团队协调，更换故障磁盘。
2. 由于集群已不可用，需从最近的全量备份和归档WAL日志中，在备用硬件上重建受损的DN节点数据目录。
3. 使用gs_basebackup从幸存的完整副本（dn_6003）拉取基础备份，并应用归档日志恢复到故障前状态。
4. 重建完成后，使用cm_ctl将新DN节点重新加入集群。
5. 对集群中所有节点的磁盘进行全面SMART健康检查，预防类似事件。

**修复操作**:

- 更换故障磁盘硬件
- 使用gs_basebackup重建DN数据目录
- 使用cm_ctl add-node将新DN加入集群
- 执行全集群磁盘健康巡检
