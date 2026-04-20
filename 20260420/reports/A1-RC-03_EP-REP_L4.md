# 分布式GaussDB因存储坏块导致DN进程崩溃及集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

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
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-03** → **A1-RC-04**: 存储介质（如SSD/HDD）出现坏块或SMART预警，导致读取或写入数据文件时发生静默损坏，数据文件内容与预期不符。
- **A1-RC-04** → **OB-054**: 损坏的数据文件（如pg_filenode.map、pg_internal.init或用户表文件）在DN进程启动或运行时被访问，触发底层I/O错误，进程日志中记录相关错误。
- **OB-054** → **OB-056**: 由于无法从损坏的数据文件中读取关键元数据或用户数据，DN进程（gaussdb）在尝试访问这些坏块时发生致命错误（PANIC），导致进程异常退出。
- **OB-056** → **OB-039**: 集群管理器（CM Agent）通过心跳检测发现该DN进程已消失，连续多次心跳探测无响应，记录心跳超时。
- **OB-039** → **OB-040**: CM Server汇总所有Agent的心跳状态，确认该DN节点已失联，将其标记为下线状态，并触发仲裁流程。
- **OB-040** → **OB-041**: 在分布式部署（一主两备）中，一个DN下线后，剩余的两个DN无法形成多数派（2/3），根据Raft/Paxos协议，集群无法继续提供读写服务，进入不可用状态。
- **OB-041** → **OB-042**: 集群状态为不可用后，CN节点拒绝所有新的客户端连接请求，已建立的连接也可能被断开，应用端出现连接被拒错误。
- **OB-041** → **OB-034**: 集群不可用状态导致主DN上的WAL发送进程（WAL Sender）停止工作，备DN无法接收到新的WAL日志，sent_lsn停滞，而备库的replay_lsn持续追赶直至停止，表现为复制延迟持续升高直至无限大。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056, OB-019
- 排除证据: 通过检查操作系统日志（/var/log/messages）和DN进程退出前的最后日志（pg_log/），未发现OOM Killer记录或进程因申请内存失败而退出的痕迹。同时，查询故障前dbe_perf.session_memory和dbe_perf.session_stat视图历史快照，显示DN内存使用率平稳，未出现突增。

### 假设 2: A1-RC-02 — 网络分区致多数派DN失联

- 支持该假设的 OB: OB-039, OB-040
- 排除证据: 使用cm_ctl query -Cvid和ping/traceroute命令检查CM节点间及CM与DN间的网络连通性，均正常。检查CM日志（$GAUSSLOG/cm/cm_agent），未发现网络连接错误的记录。同时，故障DN所在物理机的其他网络服务（如SSH）访问正常，排除了节点级网络中断。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：集群A的备库复制延迟持续升高，且增长曲线陡峭。同时，应用团队反馈部分业务查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录运维平台，首先检查复制状态。通过gsql连接CN，查询复制延迟。发现延迟并非某个固定值，而是sent_lsn已停滞。尝试连接疑似有问题的DN（dn_6002）失败。

**观察到的现象**: OB-035, OB-040, OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -h dn_6002_ip -p 40000 -d postgres -U omm -c "\q"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. pg_stat_get_wal_senders显示主DN的sent_lsn长时间未更新。2. 直接连接dn_6002端口超时。3. cm_ctl查询显示dn_6002状态为Down，集群状态为Unavailable。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-01 (通过检查OS和DB日志无OOM证据), A1-RC-02 (通过检查网络连通性和CM日志无网络分区证据)

### 根因确认 [T+25m]

排除内存和网络问题后，登录故障DN所在主机。首先检查GaussDB进程，发现已不存在。检查数据库日志（$GAUSSLOG/pg_log/dn_6002），发现进程在崩溃前有多次I/O错误记录，指向特定的数据文件。随后执行存储介质检查命令。

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_6002/postgresql-2024-10-28_*.log
```

```sql
smartctl -a /dev/sdb
```

```sql
badblocks -sv /dev/sdb
```

**确认根因**: A1-RC-03
**证据**: 1. 数据库日志显示：'PANIC: could not read block 12345 in file "base/16384/25678": read only 0 of 8192 bytes', 'FATAL:  could not open file "pg_filenode.map": Input/output error'。2. smartctl检查显示磁盘/dev/sdb的Reallocated_Sector_Ct（重映射扇区计数）和Current_Pending_Sector（当前待处理扇区）数值异常高，表明存在物理坏块。3. badblocks确认在对应区域发现坏块。

### 修复措施

由于坏块导致数据文件损坏，需更换磁盘并从备份恢复。

**修复操作**:

- 1. 通过cm_ctl set --mode=manual 将集群模式设为手动。
- 2. 联系基础设施团队更换故障磁盘。
- 3. 使用gs_basebackup从健康的备DN拉取全量备份至新磁盘。
- 4. 修改新节点配置文件，指向新数据目录。
- 5. 使用cm_ctl start -n dn_6002_ip启动该DN。
- 6. 观察CM日志，待DN重新加入集群并同步数据。
- 7. 集群状态恢复为Normal后，将模式改回自动（cm_ctl set --mode=auto）。
