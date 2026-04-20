# 分布式GaussDB因磁盘坏块导致数据页损坏及备库接管失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `数据页checksum` = `on`
  - `wal_level` = `hot_standby`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-01** → **OB-056**: 磁盘硬件（如SSD/HDD）出现坏块或介质故障，导致GaussDB DN进程在尝试读取或写入损坏的数据页时，因无法处理底层I/O错误而异常崩溃。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳机制检测到该DN节点失活，将其标记为下线状态。
- **OB-040** → **OB-043**: 由于一个DN下线，导致该DN所在的复制组（主备）或分片（分布式）可用性受损，集群整体服务能力下降，进入降级运行状态，但其他健康节点仍可提供服务。
- **OB-043** → **OB-055**: 集群降级后，运维人员尝试手动触发备DN接管故障主DN的角色。然而，备DN在启动恢复进程时，需要读取主DN的WAL日志并回放以追上数据。
- **OB-055** → **OB-048**: 备DN在回放WAL日志或应用增量数据到其本地数据文件时，尝试读取或修改某个特定的数据页。由于该数据页在物理存储上已损坏（根因），其checksum值与存储的内容不匹配，导致备DN的恢复进程因数据完整性校验失败而拒绝接管，并在日志中报出checksum错误。

## 误导假设

### 假设 1: D2-RC-02 — 脑裂致主备数据分叉

- 支持该假设的 OB: OB-043, OB-055
- 排除证据: 通过检查CM日志（`cm_ctl query -Cv`）和主备DN的WAL发送/接收状态（`select * from pg_stat_get_wal_senders();` 和 `select * from pg_stat_get_wal_receiver();`），发现故障发生前主备复制链路一直正常，sent_lsn和replay_lsn基本同步，没有出现网络分区导致的双主写入时间窗口。此外，检查故障DN的pg_xlog/目录，未发现因脑裂而产生的异常时间线分叉文件。因此排除脑裂导致数据不一致的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示集群状态为“降级”。同时，运维平台收到一条来自DN2备节点的严重告警，日志中频繁出现“invalid page in block %u of relation %s”及“page verification failed, calculated checksum %u but expected %u”的错误信息。

**观察到的现象**: OB-043, OB-048

### 排查过程 [T+10m]

DBA登录运维平台，首先使用cm_ctl检查集群状态，确认DN2主节点已下线，集群处于降级模式。尝试通过cm_ctl命令手动启动DN2主节点失败。随后登录DN2备节点，查看其pg_log日志，发现大量checksum校验失败记录，指向同一个数据文件（oid: 16401）的特定数据块。同时，备节点在尝试以主节点模式启动进行数据恢复时，也因同样的checksum错误而中止，并记录“standby reject to promote”。

**观察到的现象**: OB-040, OB-055, OB-048

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl start -n dn2_primary -D /gaussdb/data/dn2
```

```sql
tail -100 /gaussdb/data/dn2_standby/pg_log/postgresql-*.log | grep -E '(checksum|invalid page)'
```

```sql
gsql -p 26000 -d postgres -c "select * from pg_stat_get_wal_receiver();"
```

**关键发现**: 集群降级，DN2主节点无法启动。DN2备节点日志明确显示特定数据页checksum校验失败，导致其拒绝提升为主。备节点的WAL接收进程状态正常，显示与旧主断开前同步正常。

**考虑的假设**: D2-RC-01, D2-RC-02
**排除的假设**: 初步怀疑是脑裂（D2-RC-02）导致主备数据分叉，进而引发checksum不一致。

### 根因确认 [T+45m]

为了排除脑裂，DBA深入检查了CM和DN的日志。CM日志显示DN2主节点是“异常退出”，而非“网络隔离”。进一步分析，在DN2主节点异常退出前的系统日志（/var/log/messages）中，发现了磁盘控制器报出的“I/O error”和“medium error”记录，时间点与DN进程崩溃吻合。使用`smartctl -a /dev/sdb`命令检查承载DN2数据的磁盘，发现多项SMART属性（如Reallocated_Sector_Ct, Current_Pending_Sector）值严重超标，确认存在物理坏块。结合备节点报出的固定数据页错误，根因指向存储硬件故障导致的数据页物理损坏。

**确认根因**: D2-RC-01
**证据**: 1. 操作系统日志（/var/log/messages）在DN2主节点崩溃时刻记录磁盘I/O错误和介质错误。2. SMART工具检测显示磁盘存在大量重映射扇区和待处理坏块，硬件健康状态为FAILED。3. 备节点和尝试恢复的主节点均在同一物理数据块上报checksum失败，且错误位置固定，符合硬件故障导致特定位置数据损坏的特征。

### 修复措施

1. 紧急隔离故障节点DN2，避免损坏扩散。使用cm_ctl设置DN2为不可用。2. 由于数据页损坏，常规恢复手段无效。从最近的全量备份（使用gs_basebackup创建）中恢复DN2的数据目录到新的健康磁盘上。3. 利用归档的WAL日志，将恢复的DN2数据追赶到当前时间点（PITR）。4. 将恢复后的DN2作为新的备节点重新加入集群，同步数据。5. 验证数据一致性后，进行主备切换，恢复集群完整状态。6. 更换故障磁盘，并加强磁盘健康状态的监控告警。

**修复操作**:

- cm_ctl set --mode unavailable -n dn2 -D /gaussdb/data/dn2
- 更换故障磁盘硬件
- 在新磁盘上执行: gs_basebackup -D /new_gaussdb_data/dn2 -h <healthy_dn_host> -p <port> -U replica
- 配置recovery.conf并启动恢复进程
- gs_ctl build -b full -D /new_gaussdb_data/dn2
- cm_ctl switchover -n dn2_standby
- 部署磁盘SMART监控脚本
