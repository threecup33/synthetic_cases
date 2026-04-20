# 主备DN因存储静默错误导致数据页损坏，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-04_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-04 — 存储层静默错误（silent corruption） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_checksums` = `on`
  - `enable_double_write` = `on`
  - `wal_log_hints` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-04 | RC | 存储层静默错误（silent corruption） | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-04** → **OB-048**: 存储硬件（如磁盘、RAID卡、内存）或文件系统发生静默错误，导致写入或读取的数据块内容与预期不符，但未触发硬件层面的错误报告。当数据库进程读取这些损坏的数据页时，内置的checksum校验机制会检测到数据页内容与存储的checksum值不匹配，从而触发数据页校验失败错误。
- **OB-048** → **OB-041**: 在GaussDB主备集群中，当主DN（Data Node）进程在读取关键的系统表（如pg_control、pg_database等）或事务日志（WAL）时遇到checksum校验失败，进程会认为数据文件已损坏且无法继续安全运行。为了防止数据进一步损坏或产生不一致，主DN进程会主动panic退出。CM（Cluster Manager）检测到主DN进程异常退出后，会尝试启动备DN接管。然而，如果静默错误也影响了备DN的数据文件（例如，共享存储或异步复制导致错误传播），备DN在启动或回放WAL时同样会遇到checksum错误而无法成功启动，最终导致整个集群所有DN均无法提供服务，集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产GaussDB集群状态为“不可用”。所有业务应用连接数据库均失败，返回“Connection refused”或“No route to host”错误。通过CM管理界面查看，集群状态显示为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态，确认主备DN均未处于运行状态。尝试手动启动主DN，进程短暂启动后立即退出。检查DN的pg_log日志，发现关键错误信息。

**观察到的现象**: OB-048, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -M primary
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl查询显示集群状态为“Down”。手动启动主DN时，日志中立即出现“FATAL: invalid page in block 0 of relation base/16384/2608”和“PANIC: could not locate a valid checkpoint record”等错误，并伴随“page verification failed, calculated checksum X but expected Y”的明确提示。这表明数据页的checksum校验失败。接着检查备DN日志，发现类似错误，备DN在尝试回放WAL或启动时也因数据页损坏而失败。

**考虑的假设**: D2-RC-01, D2-RC-04, A1-RC-03
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）：操作系统dmesg日志和磁盘SMART信息检查未发现明确的硬件报错（如介质错误、坏道）。, A1-RC-03（存储介质硬件故障）：存储阵列管理界面未报告任何磁盘故障或降级告警，硬件层面显示正常。

### 根因确认 [T+25m]

结合日志中明确的checksum校验失败信息，以及硬件层面无告警的情况，判断为存储层静默错误。为了进一步确认，尝试使用gs_dump对未损坏的个别用户表进行逻辑备份成功，但涉及损坏系统文件的任何操作均失败。这排除了整个存储设备完全失效的可能性，指向了特定数据块的静默损坏。

**确认根因**: D2-RC-04
**证据**: 1. 数据库日志明确报告数据页checksum校验失败（OB-048）。2. 主备DN的数据库进程均因此错误而panic退出，导致集群无节点可服务（OB-041）。3. 操作系统和硬件监控未发现对应告警，符合“静默错误”特征。4. 损坏发生在数据库关键系统文件（如pg_control），导致实例完全无法启动。

### 修复措施

由于主备DN数据文件均受损且集群不可用，采取从最近的有效物理备份中恢复的策略。

**修复操作**:

- 1. 停止集群所有节点：`cm_ctl stop`。
- 2. 从备份服务器获取最近一次成功的gs_basebackup全量备份文件。
- 3. 清理损坏的数据目录：`rm -rf /gaussdb/data/dn1` 和 `/gaussdb/data/dn2`（操作前已确认备份可用）。
- 4. 使用备份文件重建主DN数据目录，并利用归档的WAL日志进行PITR恢复至故障前最近的时间点。
- 5. 基于恢复好的主DN，使用gs_basebackup重建备DN。
- 6. 重新配置并启动CM及主备集群。
- 7. 恢复后，对数据库执行全面的逻辑校验（如使用gs_dump导出对比），并建议硬件厂商对存储系统进行深度诊断。
