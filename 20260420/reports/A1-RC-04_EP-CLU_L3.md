# 分布式GaussDB集群因DN数据文件损坏导致不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: DN进程在启动或运行时，尝试读取损坏的数据文件（如表文件、索引文件、控制文件），因无法解析或校验失败而触发段错误（Segmentation Fault）或断言失败（Assertion Failure），导致进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过定期心跳检测DN进程状态。当DN进程异常退出后，CM在连续多个心跳周期内无法收到该DN的响应，触发心跳超时，从而判定该DN节点下线。
- **OB-040** → **OB-055**: CM检测到主DN下线后，会触发高可用（HA）流程，尝试将备DN提升为新主。然而，备DN在启动接管流程时，需要回放WAL日志并打开数据文件。由于主DN的数据文件损坏，备DN在回放WAL或打开数据文件时同样会遇到文件损坏错误，导致健康检查失败，因此拒绝接管。
- **OB-055** → **OB-044**: 由于备DN因数据文件损坏而拒绝接管，CM无法成功选出新的主DN。选主流程在多个备DN间反复尝试，但均因相同的数据文件损坏问题而失败，导致选主流程无法完成，集群陷入无主状态。
- **OB-044** → **OB-041**: 在分布式（CN/DN）架构下，CN需要连接主DN才能处理用户请求。由于选主流程未完成，集群中不存在可用的主DN，导致所有CN无法建立有效的数据连接。此时，任何通过CN发起的客户端连接请求都会被拒绝或超时，集群整体对外表现为不可用状态。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: DBA首先怀疑是内存问题导致DN进程被OOM Killer杀死。通过检查操作系统日志（/var/log/messages）和DN进程退出前的监控数据，发现：1）系统未记录OOM Killer事件；2）DN进程退出前，节点内存使用率（通过`free -m`和`top`查看）仅为65%，未达到触发OOM的阈值；3）检查DN日志（`pg_log/`）发现进程退出时的最后一条错误信息是“PANIC: could not read block 12345 in file "base/16384/25678": read only 0 of 8192 bytes”，明确指向数据文件I/O读取失败，而非内存不足。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA尝试通过gsql连接任意CN节点执行简单查询（`SELECT 1;`），均返回连接超时错误。CM管理界面显示集群状态为“Degraded”并快速变为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录CM主节点，使用cm_ctl工具检查集群状态。发现一个DN分片（例如dn_6001_6002）的状态异常。进一步查看该分片内各DN实例的详细状态。

**观察到的现象**: OB-056, OB-040, OB-055, OB-044

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
cm_ctl query -CvI -n dn_6001
```

```sql
cm_ctl query -CvI -n dn_6002
```

```sql
tail -100 /gaussdb/data/dn_6001/pg_log/postgresql-*.log
```

```sql
tail -100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

```sql
grep -i 'oom\|killed' /var/log/messages
```

```sql
free -m
```

```sql
dmesg | tail -20
```

**关键发现**: 1. `cm_ctl query -Cvd` 显示集群状态为“Unavailable”，dn_6001_6002分片无主节点。2. `cm_ctl query -CvI` 显示dn_6001（原主）状态为“Down”，dn_6002（备）状态为“Standby”。3. 查看dn_6001日志，发现进程在尝试读取某个表文件时发生“PANIC: could not read block ... read only 0 of 8192 bytes”错误后退出。4. 查看dn_6002日志，在CM触发其升主时，日志中记录“FATAL: could not open file "...": Invalid argument”并拒绝接管。5. 系统日志和内存监控未发现OOM迹象。

**考虑的假设**: A1-RC-01, A1-RC-04
**排除的假设**: A1-RC-01：证据见red_herrings部分。

### 根因确认 [T+25m]

基于日志中的具体错误信息，DBA确认是数据文件损坏。为了定位具体损坏的文件和范围，尝试在备DN（dn_6002）上使用gs_check工具进行数据页校验，并手动检查可疑文件。

**确认根因**: A1-RC-04
**证据**: 1. 在备DN（dn_6002）上执行 `gs_check -i CheckDataPage -U omm`，报告在特定表（oid为25678）的数据文件上发现页面校验和（checksum）不匹配或读取错误。2. 使用`dd`命令尝试读取该文件（`/gaussdb/data/dn_6002/base/16384/25678`）的特定块（block 12345），确认读取失败或返回全零数据，表明该数据块所在的磁盘扇区可能已损坏。3. 对比主备DN的该文件大小，发现一致，排除了文件未同步完整的可能性。综合日志错误和工具检查结果，确认为DN数据文件物理损坏。

### 修复措施

由于是物理损坏且主备DN文件均已损坏，无法通过简单的重启或切换恢复。需要从备份恢复受损的数据文件或整个DN分片。

**修复操作**:

- 1. 通过CM将损坏的DN分片（dn_6001_6002）从集群中隔离，防止影响其他健康分片。命令：`cm_ctl set --param --server -k cluster_status -v "manual"` 然后下线该分片。
- 2. 使用最近的物理全量备份（gs_basebackup创建）和归档的WAL日志，在备用节点上重建受损的DN实例。
- 3. 使用gs_ctl工具结合备份数据启动新的DN实例，并重放WAL至最新时间点。
- 4. 将重建好的DN实例重新加入集群，并恢复其主备关系。命令：`cm_ctl set --param --server -k cluster_status -v "normal"` 并添加新节点。
- 5. 验证集群状态和业务数据一致性。
- 6. 后续建议：增加存储层RAID配置以提高冗余；定期使用gs_check进行数据页健康检查。
