# 文件系统损坏导致GaussDB分布式集群多数派DN异常退出引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-07** → **OB-056**: 文件系统损坏导致数据库进程（DN）在尝试读取或写入关键数据文件（如pg_control、数据页）时遭遇I/O错误，进程因无法继续运行而异常崩溃退出。
- **OB-056** → **OB-039**: 多个DN进程相继因文件系统I/O错误而异常退出，导致这些节点无法响应集群管理器（CM）发送的心跳检测请求，CM连续多次收不到心跳响应，判定为心跳超时。
- **OB-039** → **OB-040**: CM根据连续心跳超时的检测结果，更新集群状态，将对应DN节点的状态标记为下线（Down）。
- **OB-040** → **OB-045**: 当超过半数的DN被CM检测为下线时，集群无法满足多数派存活的要求，导致当前主DN（Primary）自动降级，且剩余的存活节点因无法形成新的多数派而无法完成选主流程，集群进入无主状态。
- **OB-045** → **OB-041**: 集群处于无主状态，所有数据节点（DN）均无法提供读写服务，客户端发起的任何数据库连接或查询请求都无法得到有效处理，集群整体对外表现为不可用。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查操作系统日志（/var/log/messages）和数据库日志（pg_log），未发现OOM Killer记录或数据库进程因内存不足（"out of memory"）而退出的相关日志。同时，使用gsql连接尚存活的CN节点，查询dbe_perf.session_memory_detail视图，未发现异常高内存占用的会话。在故障发生前，监控系统显示各节点内存使用率平稳，未出现突增现象，排除了内存突增导致进程退出的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，提示GaussDB集群状态为不可用。通过CM管理界面查看，集群状态显示为"Unavailable"，所有业务应用均报告数据库连接失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先尝试使用gsql连接集群的CN节点，连接被拒绝。随后使用cm_ctl工具检查集群状态。发现三个DN节点中，有两个状态为"Down"，一个状态为"Unknown"。CM日志显示选主流程反复启动但均失败。初步怀疑是多数派DN故障。

**观察到的现象**: OB-040, OB-044, OB-045

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /var/chroot/cm/cm_server/log/cm_server.log
```

**关键发现**: cm_ctl query显示DN1、DN2状态为Down，DN3状态为Unknown。CM日志频繁打印"Failed to elect a new primary, because the number of available nodes is less than majority"。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-07
**排除的假设**: A1-RC-01：检查内存监控和日志后排除；A1-RC-02：检查网络设备日志和节点间ping/telnet测试，网络连通性正常，排除网络分区。

### 根因确认 [T+25m]

DBA登录到状态为Down的DN1和DN2节点，检查数据库进程和日志。发现gaussdb进程已不存在。查看数据库日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log），发现大量"could not read block XXX in file \"base/XXX/XXX\": Input/output error"和"PANIC: could not locate a valid checkpoint record"错误，随后进程终止。检查操作系统日志（/var/log/messages），发现更早时间有内核报错"EXT4-fs error (device sdb1): ext4_find_entry: reading directory #XXXXXX block"。尝试手动启动DN进程（gs_ctl start -D /data/dn1），启动失败，报错无法读取控制文件。执行文件系统检查命令fsck时，提示文件系统存在严重错误，需要修复。

**执行的命令**:

```sql
ps -ef | grep gaussdb
```

```sql
tail -50 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log
```

```sql
grep -i error /var/log/messages
```

```sql
gs_ctl start -D /data/dn1
```

```sql
fsck -y /dev/sdb1
```

**确认根因**: A1-RC-07
**证据**: 1. 数据库日志明确显示因I/O错误导致读取数据块和检查点记录失败，引发PANIC。2. 操作系统内核日志显示EXT4文件系统错误。3. 手动启动数据库失败。4. fsck检查确认文件系统损坏，且故障前未完成修复。这直接导致两个DN的数据目录不可读，进程异常退出(OB-056)。

### 修复措施

1. 紧急申请维护窗口。2. 从健康的第三个节点（DN3）使用gs_basebackup进行全量备份。3. 对损坏的文件系统（/dev/sdb1）执行完整的离线fsck修复。4. 格式化并重建损坏的文件系统（根据损坏程度选择）。5. 将备份数据恢复到修复后的存储上。6. 重新配置并启动DN1和DN2节点，将其以备机方式加入集群。7. 使用cm_ctl切换或重建集群，恢复服务。8. 后续加强存储硬件监控和定期文件系统健康检查。

**修复操作**:

- 执行fsck修复文件系统
- 从DN3执行gs_basebackup
- 重建数据目录并恢复数据
- cm_ctl restart -n all 重启集群
