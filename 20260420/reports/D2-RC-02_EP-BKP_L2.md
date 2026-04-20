# 主备脑裂导致数据分叉，引发备份进程因数据页损坏而失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-02_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-02 — 脑裂致主备数据分叉 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `enable_data_replicate` = `on`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-02 | RC | 脑裂致主备数据分叉 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-02** → **OB-045**: 网络分区导致主备DN之间心跳中断，CM（Cluster Manager）无法感知对方状态，原主备节点均认为自己是主节点并接受写入，形成脑裂。CM无法完成选主流程，集群进入无主状态。
- **OB-045** → **OB-048**: 在无主状态下，两个‘主节点’独立处理写入，导致同一数据页在不同节点上被不同事务修改，产生分叉。当网络恢复，CM强制将其中一个节点降为备库并尝试回放WAL时，回放进程会读取到与自身数据页内容不符的WAL记录，触发数据页checksum校验失败。
- **OB-048** → **OB-050**: gs_basebackup备份进程在读取数据文件时，会校验数据页的checksum。当遇到checksum校验失败的损坏页时，备份进程会因无法安全读取数据而报错退出，返回非0的退出码。

## 诊断过程

### 告警触发 [T+0m]

夜间例行全量备份任务失败告警。运维人员查看备份日志，发现gs_basebackup命令执行失败，退出码为1，日志中提示“page verification failed”。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录到主库节点，首先检查备份目标路径空间和进程状态，均正常。尝试手动执行备份命令复现问题。同时检查数据库集群状态。

**观察到的现象**: OB-050

**执行的命令**:

```sql
df -h /backup
```

```sql
gs_basebackup -D /backup/full_$(date +%Y%m%d) -h 192.168.1.10 -p 5432 -U backup_user -W
```

```sql
cm_ctl query -Cv
```

**关键发现**: 手动执行gs_basebackup同样失败，报错“ERROR: page verification failed, calculated checksum 12345 but expected 67890”。cm_ctl查询显示集群状态为“Normal”，但进一步查看pg_log发现，在备份失败时间点前约1小时，有大量“WARNING: could not receive data from client: Connection timed out”和“FATAL: the database system is starting up”的日志交替出现。

**考虑的假设**: D2-RC-01, D2-RC-02
**排除的假设**: D2-RC-01：硬件故障致数据页损坏。检查磁盘SMART信息（smartctl -a /dev/sdb）无异常，且系统其他服务I/O正常，初步排除存储硬件问题。

### 根因确认 [T+45m]

深入分析故障时间段的集群日志和WAL信息，以确认数据不一致的来源。

**确认根因**: D2-RC-02
**证据**: 1. 查询备库的pg_stat_replication和WAL回放位置：在备库执行`select * from pg_stat_get_wal_receiver();` 发现有一段时间receiver状态异常。2. 对比主备库关键表的行数：在主备库分别执行`select count(*) from critical_table;`，结果不一致。3. 检查CM日志（/var/log/cm/cm_agent.log）：发现故障时间段内有“DN heartbeat timeout”和“arbitration failed”的记录，表明出现了网络分区，CM曾尝试仲裁但失败，导致两个DN都认为自己是主节点。这证实了脑裂的发生，进而导致数据分叉和后续的checksum校验失败。

### 修复措施

修复数据不一致并重建备份。由于脑裂后双方都有写入，需要根据业务重要性选择一份数据作为基准进行恢复。

**修复操作**:

- 1. 停止两个数据库节点：`gs_ctl stop -D /data/gaussdb/data`。
- 2. 基于业务确认，选择原主节点数据作为基准。使用原备节点数据目录进行物理覆盖恢复。
- 3. 重新配置复制关系，确保CM配置正确。
- 4. 启动集群：`cm_ctl start`。
- 5. 数据恢复后，重新执行备份任务：`gs_basebackup -D /backup/full_recovery -h 192.168.1.10 -p 5432 -U backup_user -W`，备份成功。
- 6. 复盘网络分区原因，加固网络链路。
