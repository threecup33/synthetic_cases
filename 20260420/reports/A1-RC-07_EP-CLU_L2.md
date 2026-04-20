# 文件系统损坏导致多DN启动失败及集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_directory` = `/gaussdb/data/dn1`
  - `enable_dcf` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-07** → **OB-054**: 文件系统元数据损坏（如inode表、超级块）导致数据库进程在启动时尝试读取或写入数据目录（如pg_xlog, base目录）时，底层文件系统驱动返回I/O错误（如EIO），进程无法正常初始化数据文件句柄，启动失败。
- **OB-054** → **OB-040**: DN进程因I/O错误启动失败后，CM（Cluster Manager）通过定期心跳检测（如gs_ctl query）发现该DN进程不存在或状态异常，连续多次心跳超时后，CM将该DN标记为下线状态，并更新集群状态视图。
- **OB-040** → **OB-041**: 在分布式（一主两备）或多数派主备架构中，当超过半数的DN（本例中为2个）因相同原因被CM检测为下线时，集群无法满足数据一致性和高可用性所需的最小副本数要求，CM将集群整体状态置为不可用（Unavailable），拒绝所有读写请求以保护数据一致性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。通过gsql连接任意CN节点均失败，返回“FATAL: The cluster is unavailable.”错误。CM管理界面显示集群状态为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录CM主节点，使用cm_ctl查询集群详细状态。发现DN1和DN2状态为“Down”，DN3状态为“Normal”。尝试在主机上手动启动故障的DN进程。

**观察到的现象**: OB-040, OB-054

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -M standby
```

```sql
gs_ctl start -D /gaussdb/data/dn2 -M standby
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
tail -100 /gaussdb/data/dn2/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl显示DN1和DN2状态异常。手动启动命令均失败。日志中显示大量类似“PANIC: could not open file "/gaussdb/data/dn1/base/16384/12345": Input/output error”和“FATAL: could not open relation mapping file "global/pg_filenode.map": Input/output error”的错误。错误集中在读取数据文件或目录时发生。DN3日志正常。

**考虑的假设**: A1-RC-03, A1-RC-04
**排除的假设**: A1-RC-03（存储介质硬件故障）：检查两个故障DN所在主机的磁盘SMART信息（smartctl -a /dev/sdb），未报告任何关键错误或预警。同时，运行在同一物理磁盘上的其他非数据库服务文件访问正常，初步排除磁盘物理坏道。, A1-RC-04（DN数据文件损坏）：数据文件损坏通常具有随机性，且pg_verify_checksums工具可检测。但当前错误表现为对多个不同数据文件和元数据文件的广泛I/O错误，指向更底层的存储访问问题，而非个别文件损坏。

### 根因确认 [T+25m]

由于错误信息指向底层文件系统I/O，且涉及两个独立DN实例（但共享存储或相同文件系统？），怀疑是文件系统层面问题。检查文件系统挂载点和状态。尝试对数据库数据目录执行简单的文件系统操作。

**确认根因**: A1-RC-07
**证据**: 执行命令 `ls -la /gaussdb/data/dn1/global/` 时，命令卡住并最终返回“Input/output error”。执行 `dmesg | grep -i error` 发现内核日志中有大量关于文件系统（ext4）的错误：“EXT4-fs error (device sdb1): ext4_find_entry: reading directory #xxxxxx block”。确认两个故障DN的数据目录均位于同一个未正确修复的ext4文件系统分区（/dev/sdb1）上。该分区在之前一次异常断电后，文件系统损坏，但未执行fsck检查修复。数据库进程尝试访问损坏的元数据区域时触发持续I/O错误，导致DN无法启动。

### 修复措施

1. 协调业务停机窗口。2. 从健康的DN3备份中恢复数据（需评估数据完整性）。3. 对损坏的文件系统分区进行卸载、fsck修复、重新挂载。4. 使用gs_basebackup从DN3重建DN1和DN2的数据目录。5. 启动DN1和DN2，并通过cm_ctl将集群恢复至正常状态。

**修复操作**:

- umount /gaussdb
- fsck -y /dev/sdb1
- mount /dev/sdb1 /gaussdb
- gs_basebackup -D /gaussdb/data/dn1 -h <DN3_IP> -p <PORT> -U replica -M standby -v
- gs_basebackup -D /gaussdb/data/dn2 -h <DN3_IP> -p <PORT> -U replica -M standby -v
- cm_ctl start -n <node1_id>
- cm_ctl start -n <node2_id>
- cm_ctl query -Cvd
