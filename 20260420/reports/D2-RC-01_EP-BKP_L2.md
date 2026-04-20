# 数据页损坏导致DN异常退出及备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `data_checksums` = `on`
  - `wal_log_hints` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-01** → **OB-048**: 存储介质（如SSD/HDD）出现物理坏块或位翻转，导致存储在数据页中的原始数据发生静默损坏。当数据库进程读取该损坏的数据页时，会计算其checksum并与页头存储的checksum值进行比对，因数据不一致而触发校验失败。
- **OB-048** → **OB-056**: 当GaussDB DN进程在读取数据页时检测到checksum校验失败，这是一个严重的数据完整性问题。为了保护数据一致性，DN进程会主动触发panic并异常退出，以防止将损坏的数据进一步传播或用于查询计算。
- **OB-056** → **OB-050**: gs_basebackup备份进程在运行时需要与主DN建立连接并读取数据文件。当目标DN进程因数据页损坏而异常退出后，备份进程无法连接到该DN，连接中断导致备份任务失败，进程以非0退出码退出。

## 诊断过程

### 告警触发 [T+0m]

夜间例行全量备份任务失败告警。运维平台显示，使用gs_basebackup对集群进行物理备份时，进程异常退出，返回码为1。备份日志中仅显示"connection to server was lost"，未完成任何数据文件的拷贝。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

首先检查备份目标路径和网络连通性，然后登录集群检查DN状态。发现其中一个DN（dn_6002）进程不存在，而其他DN和CN均运行正常。尝试手动启动该DN失败，进程日志显示在启动恢复过程中读取某个特定数据文件时发生错误。

**观察到的现象**: OB-056, OB-048

**执行的命令**:

```sql
cm_ctl query
```

```sql
gs_ctl start -D /gaussdb/data/dn_6002 -M standby
```

```sql
tail -100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl查询显示dn_6002状态为Down。手动启动命令报错，进程日志中包含关键信息："PANIC: invalid page in block 12345 of relation base/16384/54321" 和 "checksum verification failed"。

**考虑的假设**: D2-RC-01, D2-RC-04, A1-RC-03
**排除的假设**: D2-RC-04（存储层静默错误）：虽然现象类似，但日志明确提示了checksum校验失败，这通常表明数据在存储后发生了物理改变，更指向硬件故障而非纯粹的静默逻辑错误。, A1-RC-03（存储介质硬件故障）：这是一个可能的根因，但A1类别描述的是导致多数派DN故障的硬件问题。本案例中仅单个DN受影响，集群未进入不可用状态，因此归入D2类别（数据存储不一致）下的硬件故障更为精确。

### 根因确认 [T+25m]

根据错误日志定位到具体的损坏数据页。为了进一步确认是存储硬件问题，在操作系统层面使用dd命令尝试读取损坏文件对应的磁盘块，并检查磁盘SMART状态。

**确认根因**: D2-RC-01
**证据**: 1. 数据库日志明确记录数据页checksum校验失败（OB-048），并导致DN进程panic退出（OB-056）。2. 使用`dd if=/dev/sdb1 of=/dev/null bs=8k skip=12345 count=1`读取对应物理块时，命令执行缓慢并最终报告I/O错误。3. 使用`smartctl -a /dev/sdb`检查磁盘，发现`Reallocated_Sector_Ct`（重映射扇区计数）和`Current_Pending_Sector`（当前待处理扇区）数值异常增高，确认磁盘存在物理坏道。

### 修复措施

由于是单个DN的数据文件损坏，且集群其他节点正常，采取从健康副本恢复该DN的策略。

**修复操作**:

- 1. 联系硬件团队更换故障磁盘。
- 2. 使用cm_ctl工具将故障DN（dn_6002）从集群中临时移除：`cm_ctl set --param --agent --node=node2 --dn=dn_6002 -d down`。
- 3. 在更换磁盘后的新存储上，使用gs_basebackup从该分片的主DN（dn_6001）拉取一份完整的数据目录：`gs_basebackup -h <primary_ip> -p <port> -D /new_data/dn_6002 -X stream`。
- 4. 修改新数据目录的配置（如postgresql.conf中的端口、数据目录路径等），确保与原有配置一致。
- 5. 使用cm_ctl将恢复后的dn_6002重新加入集群：`cm_ctl set --param --agent --node=node2 --dn=dn_6002 -d up`。
- 6. 验证集群状态全为Normal，并重新执行备份任务，确认成功。
- 7. 对损坏数据页对应的表执行`VACUUM FULL`或从逻辑备份中恢复受影响的数据（如果应用层有报错）。
