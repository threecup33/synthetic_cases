# 主DN因文件系统损坏异常退出导致集群复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_standby_names` = `*`
  - `wal_log_hints` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-07** → **OB-056**: 文件系统损坏导致数据库进程（DN）在尝试读取或写入关键数据文件（如WAL日志、数据页）时遭遇I/O错误，进程因无法继续正常运行而异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控DN进程状态。当DN进程异常退出后，CM无法收到该DN的心跳响应，连续超时后，CM会将该DN标记为下线状态。
- **OB-040** → **OB-034**: 在主备集群中，CM检测到主DN下线后，会触发备DN的升主流程。在备DN完成升主并开始提供服务之前，整个集群处于不可写状态，主备复制链路中断，导致从监控视角看，备库的接收和回放LSN停止增长，复制延迟持续升高直至无限大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟持续升高，且延迟值已超过设定的严重阈值（例如超过10分钟）。通过gsql连接主库查询`pg_stat_replication`，发现`sent_lsn`和`flush_lsn`不再增长，`state`状态异常。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先尝试排查网络和备库问题。使用gsql连接备库，查询`pg_stat_wal_receiver`，发现接收进程状态正常但未收到新数据。使用`cm_ctl query`查看集群状态，发现主DN状态显示为`Down`。登录主DN所在主机，使用`ps -ef | grep gaussdb`发现主DN的gaussdb进程已不存在。检查主DN的日志文件`$GAUSSLOG/pg_log/dn_6001/postgresql-*.log`，发现大量关于文件读取/写入失败的I/O错误日志，例如`"could not read block XXX in file \"base/XXX/XXX\": Input/output error"`。同时，操作系统`dmesg`日志中也出现了文件系统相关的错误信息（如ext4错误）。

**观察到的现象**: OB-056, OB-040, OB-034

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -h standby_ip -p 26000 -d postgres -c "SELECT status, receive_start_lsn, received_lsn FROM pg_stat_wal_receiver;"
```

```sql
cm_ctl query -Cvid
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log
```

```sql
dmesg | tail -50
```

**关键发现**: 主DN进程已消失。数据库日志和操作系统内核日志均指向存储I/O错误。CM已检测到主DN下线。

**考虑的假设**: A1-RC-03, A1-RC-04, A1-RC-07
**排除的假设**: A1-RC-03 (存储介质硬件故障): 使用`smartctl`检查磁盘SMART状态，未发现明确的硬件故障预警。, A1-RC-04 (DN数据文件损坏): 虽然日志报数据页读错误，但错误发生在多个不同文件，且伴随文件系统错误日志，更倾向于文件系统层面问题而非单一数据文件损坏。

### 根因确认 [T+25m]

为了进一步确认，尝试在主机上对数据库数据目录所在分区执行`fsck`检查。由于是生产环境主目录，先尝试以只读模式检查。检查报告显示文件系统存在不一致的元数据（如inode链接数错误、孤立的inode等），确认文件系统已损坏。询问系统管理员得知，该服务器近期经历过异常断电，但后续未对数据库所在分区执行完整的`fsck`检查和修复。

**确认根因**: A1-RC-07
**证据**: 1. 数据库日志和`dmesg`显示广泛的I/O错误。2. `fsck`只读检查确认文件系统存在结构性损坏。3. 有异常断电历史且未进行修复。这三者共同指向根因是文件系统损坏未完成fsck，最终导致DN进程在访问损坏区域时异常退出。

### 修复措施

1. 首要目标是恢复服务。由于主DN已无法启动，且文件系统损坏，决定启用备库接管。使用`cm_ctl switchover`或`gs_ctl failover`（视CM状态）将备库提升为新主库。2. 对原主DN主机，卸载数据库数据目录所在文件系统，使用`fsck -y`进行强制修复。3. 修复完成后，将原主DN主机作为新的备库，通过`gs_basebackup`从新主库拉取全量数据重新搭建备库。4. 将新备库加入集群。5. 制定策略，确保服务器异常重启后，对关键分区执行`fsck`检查。

**修复操作**:

- 执行 cm_ctl switchover 或 gs_ctl failover 进行主备切换。
- 修复原主机文件系统: `umount /data; fsck -y /dev/sdX; mount /data`。
- 在新备库（原主机）执行: `gs_basebackup -D /data/db -h new_primary_ip -p 26000 -U replica -W`。
- 修改新备库的postgresql.conf和pg_hba.conf，启动备库进程。
- 在新主库执行 `gs_ctl build -D /data/db -b full` (如果需要) 或通过CM添加节点。
