# 备DN存储坏块导致进程崩溃引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`
  - `wal_sender_timeout` = `60s`
  - `recovery_time_target` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: 备DN所在服务器的存储介质（如SSD/HDD）出现物理坏块，导致数据库进程在读取或写入WAL日志、数据文件时遭遇I/O错误，引发进程崩溃退出。
- **OB-056** → **OB-034**: 备DN进程因I/O错误崩溃后，主DN的WAL sender进程无法向其发送WAL日志，备库的WAL replay进程停止工作，导致sent_lsn与replay_lsn之间的差距（复制延迟）持续增大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中一个数据分片（shard）的主备复制延迟持续升高，且无收敛迹象。告警显示备DN（dn_6002）的replay_lsn长时间未更新。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主CN节点，使用gsql连接数据库，查询复制状态。发现备DN（dn_6002）的state为'Down'，且sent_lsn与replay_lsn差距巨大。尝试通过cm_ctl查询备DN状态，发现其进程已不存在。

**观察到的现象**: OB-034, OB-056

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, state FROM pgxc_node WHERE node_name='dn_6002';"
```

```sql
cm_ctl query -CvdD
```

```sql
ssh standby_host "ps aux | grep gaussdb | grep dn_6002"
```

**关键发现**: 1. 查询显示发送到dn_6002的WAL sender进程状态异常。2. cm_ctl显示dn_6002状态为'Down'。3. 登录备DN所在服务器，发现gaussdb进程已退出。4. 检查备DN的pg_log，发现大量'I/O error'和'could not read block'相关错误日志，进程最终因PANIC退出。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-04
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：通过ping和traceroute测试，备DN服务器网络连通性正常，排除网络问题。, A1-RC-04 (DN数据文件损坏)：虽然日志提示读块错误，但需要进一步区分是软件层数据损坏还是底层硬件故障。

### 根因确认 [T+25m]

在备DN服务器上，检查操作系统日志（/var/log/messages）和磁盘SMART状态，发现磁盘控制器报告了大量介质错误和重映射扇区计数激增，确认存在物理坏块。

**确认根因**: A1-RC-03
**证据**: 1. 操作系统日志显示对应磁盘设备（如/dev/sdb）报告'I/O error'和'medium error'。2. 执行`smartctl -a /dev/sdb`命令，SMART属性`Reallocated_Sector_Ct`和`Current_Pending_Sector`数值极高，远超阈值，确认为存储介质硬件故障。故障磁盘正是GaussDB数据目录所在盘。

### 修复措施

由于是硬件故障，需更换磁盘并重建备DN。

**修复操作**:

- 1. 联系硬件运维团队，对故障服务器进行磁盘更换。
- 2. 使用`gs_dropnode`和`gs_expansion`工具，将故障的dn_6002节点从集群中移除。
- 3. 在新磁盘上初始化数据目录，使用`gs_ctl build`或`gs_expansion`命令，以主DN（dn_6001）为源，重新构建备DN（dn_6002）。
- 4. 验证复制状态恢复正常，监控延迟降为0。
- 5. 建议对同批次磁盘进行预防性检查和更换。
