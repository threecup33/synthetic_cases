# 分布式GaussDB集群因数据盘坏块导致DN进程反复崩溃，最终集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_dcf` = `on`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5433 remotehost=192.168.1.11 remoteport=5433`
  - `replconninfo2` = `localhost=192.168.1.10 localport=5433 remotehost=192.168.1.12 remoteport=5433`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: DN数据盘出现物理坏块，导致数据库进程在读取或写入关键数据文件（如pg_control、数据页）时遭遇不可恢复的I/O错误，进程因SIGBUS或SIGSEGV信号而崩溃退出。
- **OB-056** → **OB-041**: 在分布式（一主两备）部署下，一个DN进程异常退出后，CM（Cluster Manager）尝试在其他节点重启该DN。但由于坏块位于数据文件，重启进程在初始化阶段读取损坏文件时再次失败，导致该DN无法恢复。当多数派（2/3）的DN实例持续不可用时，集群仲裁机制判定集群无法提供一致性服务，CM将集群状态置为不可用（Unavailable），拒绝所有客户端连接。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产GaussDB集群状态为“不可用”。所有业务应用连接数据库均失败，报错“FATAL: The cluster is unavailable.”。通过CM管理界面查看，集群状态确认为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先通过CM工具检查集群各组件状态。发现其中一个数据节点（DN 6002）的状态反复在“Down”和“Starting”之间切换，无法稳定运行。查看该DN的pg_log，发现大量PANIC级别的错误日志，提示“could not read block 8192 in file "base/16384/12345": read only 0 of 8192 bytes”以及“invalid page header in block 8192 of relation base/16384/12345”。同时，操作系统日志（/var/log/messages）中出现了对应时间点的磁盘I/O错误记录（kernel: sd 0:0:0:0: [sdb] Unhandled sense code）。

**观察到的现象**: OB-056, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check -B
```

```sql
gsql -d postgres -p 5433 -c "select * from pg_stat_get_status();"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

```sql
grep -E '(PANIC|ERROR|FATAL)' /gaussdb/data/dn1/pg_log/postgresql-2024-*.log | tail -20
```

```sql
grep 'sdb' /var/log/messages | tail -10
```

**关键发现**: DN 6002进程因读取数据文件时遇到I/O错误而反复崩溃。操作系统日志显示底层磁盘设备(sdb)报告了硬件错误。集群因DN 6002无法恢复，导致多数派DN不可用，进而进入不可用状态。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-04
**排除的假设**: A1-RC-02（网络分区）：使用ping和cm_ctl query -Cvid检查，节点间网络连通性正常，CM心跳通信无中断，排除网络问题。, A1-RC-04（纯数据文件损坏）：虽然日志提示数据文件损坏，但结合操作系统层级的磁盘I/O错误日志，指向了更底层的存储介质问题，而非单纯的数据库逻辑损坏。

### 根因确认 [T+15m]

为确认存储硬件状态，在操作系统层面对疑似故障磁盘执行SMART检测。检测结果显示多项关键属性（Reallocated_Sector_Ct, Current_Pending_Sector）的RAW值异常高，表明磁盘存在大量重映射扇区和待处理坏块，已处于物理故障状态。

**确认根因**: A1-RC-03
**证据**: 1. 执行命令 `smartctl -a /dev/sdb` 输出显示：`Reallocated_Sector_Ct` 值为 150（阈值5），`Current_Pending_Sector` 值为 8（阈值0）。2. DN日志中的文件读取错误（block 8192）与磁盘报告的待处理坏块位置相符。3. 尝试使用 `dd` 命令读取报错的文件块同样失败，确认是物理层不可读。

### 修复措施

立即启动应急预案：1. 联系基础设施团队紧急更换故障硬盘。2. 由于坏块导致部分数据不可用，从最近的全量备份（gs_basebackup）和完整的WAL归档日志中，在新的健康磁盘上重建受损的DN实例。3. 使用gs_ctl工具将重建的DN以备机模式加入集群，追赶数据。4. 数据同步完成后，通过CM执行switchover，将业务流量切换至已恢复的节点。5. 事后对全集群存储进行一轮全面的SMART健康检查。

**修复操作**:

- 更换物理故障磁盘 /dev/sdb。
- 在新磁盘上，从备份服务器使用 gs_basebackup -h backup_host -p 5433 -D /gaussdb/data/dn1_new -U repl_user 获取基础备份。
- 配置 recovery.conf 并拷贝所有归档WAL日志，使用 gs_ctl start -D /gaussdb/data/dn1_new -M standby 启动为备机。
- 待备机回放日志追平后，使用 cm_ctl switchover -n 2（将原故障节点角色切换为备机，原健康备机提升为主机）。
- 执行 smartctl -t long /dev/sdX 对所有数据库节点磁盘进行长测试。
