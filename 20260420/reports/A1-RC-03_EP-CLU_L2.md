# 分布式集群因存储坏块导致多数派DN下线，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: DN进程在读取或写入数据文件时，因存储介质存在物理坏块，导致I/O系统调用（如read/write）返回致命错误（如EIO），进程无法继续运行而崩溃退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制持续监控各DN进程状态。当DN进程异常退出后，CM无法收到该DN的心跳响应，在连续多次心跳超时后，CM判定该DN节点已下线。
- **OB-040** → **OB-041**: 在分布式部署（一主两备）中，多数派（2/3）DN是保证集群可用的基础。当CM检测到两个DN（构成多数派）因同一根因相继下线后，集群无法满足多数派存活条件，CM将集群状态置为不可用，停止所有服务。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示GaussDB集群状态为“不可用”。业务应用反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录集群管理节点，使用cm_ctl工具检查集群状态，发现两个DN（dn_6001, dn_6002）状态为“Down”，集群状态为“Unavailable”。尝试通过gsql连接任一CN节点均被拒绝。检查CM日志（/var/log/cm/cm_agent.log），发现大量关于dn_6001和dn_6002心跳丢失的告警。

**观察到的现象**: OB-040, OB-041, OB-042

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -h 192.168.1.10 -p 25308 -d postgres -U omm -W '******' -c '\l'
```

```sql
tail -100 /var/log/cm/cm_agent.log
```

**关键发现**: 集群状态为Unavailable。cm_ctl query显示dn_6001和dn_6002状态为Down。CM日志显示这两个DN进程已停止响应心跳。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-05
**排除的假设**: A1-RC-02（网络分区）：检查网络设备及节点间ping/telnet端口，网络连通性正常，排除网络分区。, A1-RC-05（内存泄漏）：登录dn_6001和dn_6002所在主机，检查系统日志（/var/log/messages）和GaussDB日志（/data/gaussdb/log/pg_log/），未发现OOM Killer记录或进程因内存不足被终止的迹象。

### 根因确认 [T+25m]

分别登录dn_6001和dn_6002所在主机。首先检查GaussDB DN进程的日志文件（/data/gaussdb/log/pg_log/postgresql-2024-*.log）。发现两个DN的日志末尾均存在类似的致命错误信息，表明进程在尝试读取特定数据文件时遇到了I/O错误。随后，使用smartctl工具检查对应数据盘的健康状态，发现SMART属性中“Reallocated_Sector_Ct”（重映射扇区计数）和“Current_Pending_Sector”（当前待处理扇区）数值异常高，确认存在物理坏块。两个DN的数据目录恰好部署在同一批次的物理磁盘上，同时发生故障。

**确认根因**: A1-RC-03
**证据**: 1. DN日志（postgresql-*.log）中存在明确的I/O错误记录，如“PANIC: could not read block XXX of relation YYY: read only 0 of 8192 bytes”、“FATAL: could not open file "base/XXX/YYY": Input/output error”。2. smartctl -a /dev/sdb 输出显示“Reallocated_Sector_Ct”和“Current_Pending_Sector”值远超阈值，磁盘健康状态为“FAILED”。

### 修复措施

1. 立即联系硬件供应商更换故障磁盘。2. 从健康的第三个DN（dn_6003）备份中，使用gs_basebackup重建故障的dn_6001和dn_6002实例。3. 使用cm_ctl工具将重建后的DN重新加入集群，并启动数据同步。4. 验证集群状态恢复为“Normal”，业务连接和查询恢复正常。5. 制定计划，将集群数据目录迁移至更可靠的存储设备（如RAID）。

**修复操作**:

- 更换故障物理磁盘
- 使用 gs_basebackup -h dn_6003_host -p 15400 -D /new_data_dir -U repl_user 重建数据目录
- cm_ctl start -n dn_6001
- cm_ctl start -n dn_6002
- cm_ctl switch -n dn_6001
- cm_ctl switch -n dn_6002
- 验证集群状态和业务功能
