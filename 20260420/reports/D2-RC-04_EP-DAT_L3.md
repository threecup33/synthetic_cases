# 分布式GaussDB集群因静默错误致备DN拒绝接管引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-04_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-04 — 存储层静默错误（silent corruption） |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_replicate_buffer_size` = `16MB`
  - `enable_data_replicate` = `on`
  - `page_checksums` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-04 | RC | 存储层静默错误（silent corruption） | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-04** → **OB-055**: 备DN在启动或回放WAL时，读取到主DN同步过来的包含静默错误的数据页，导致数据页checksum校验失败。备DN出于数据一致性保护，拒绝以损坏的数据页状态接管为主DN。
- **OB-055** → **OB-040**: 由于备DN拒绝接管，当主DN因其他原因（如计划内重启）下线时，集群无法完成自动主备切换。CM（Cluster Manager）在等待备DN接管超时后，检测到该DN分片无可用主节点，因此报告该DN下线。
- **OB-040** → **OB-041**: 在分布式GaussDB中，若一个或多个DN分片因无主节点而不可用，整个集群将无法提供完整的读写服务，CM会将集群状态标记为不可用（Unavailable），以防止数据不一致。
- **OB-041** → **OB-042**: 集群进入不可用状态后，CM会指令所有CN（Coordinator Node）拒绝新的客户端连接请求，以阻止业务访问到不完整或错误的数据。
- **OB-041** → **OB-048**: 在集群不可用后，DBA介入排查。通过检查各DN日志，或在CN上使用gsql连接尚存的DN，查询`pg_catalog.gs_read_error_log`或直接检查DN的`pg_log`，发现了备DN启动失败时记录的数据页checksum校验失败的具体错误日志。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-048
- 排除证据: DBA检查了存储硬件（磁盘）的SMART状态，未发现预警或错误。同时，对主DN所在服务器的其他文件系统进行`badblocks`扫描和`dd`读写测试，均未发现异常。此外，静默错误通常只影响特定数据块，而硬件故障往往有更广泛的I/O错误或系统日志记录，这些在本案例中均未出现。

## 诊断过程

### 告警触发 [T+0m]

监控平台告警显示，GaussDB分布式集群状态变为'不可用'。业务应用大量报错，提示数据库连接被拒绝。

**观察到的现象**: OB-041, OB-042

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态。发现其中一个DN分片（例如dn_6001）状态异常，其备节点显示为'Unknown'，主节点已下线。尝试手动使用gs_ctl启动备DN失败。检查CM日志发现备DN拒绝接管的记录。初步怀疑是硬件故障导致数据页损坏，使得备DN无法启动。

**观察到的现象**: OB-040, OB-055

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -Z datanode
```

```sql
tail -100 /gaussdb/log/cm/cm_agent.log
```

**关键发现**: cm_ctl显示集群状态为'Unavailable'，dn_6001分片无主节点。gs_ctl启动备DN时进程很快退出。CM日志中有'standby node refuse to promote'相关条目。

**考虑的假设**: D2-RC-01

### 根因确认 [T+25m]

深入检查问题DN的日志。在备DN的pg_log中发现了明确的checksum校验失败错误，指向某个特定表的某个数据文件。为了排除通用硬件故障，DBA检查了存储硬件SMART信息并进行了基础I/O测试，均无异常。同时，主DN在故障前运行正常，未报告I/O错误。结合checksum仅对个别页面失败的现象，判断为存储层静默错误。该错误可能在数据从主DN通过复制缓冲区同步到备DN的过程中，或在备DN本地写入时发生，导致备DN持有的页面副本损坏。

**执行的命令**:

```sql
tail -n 50 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
smartctl -a /dev/sdb
```

```sql
badblocks -sv /dev/sdb1 1024 2048
```

```sql
dd if=/dev/zero of=/tmp/test bs=4k count=1000 oflag=direct
```

**确认根因**: D2-RC-04
**证据**: 1. 备DN日志明确记录：'invalid page in block XXX of relation base/XXX/XXX'，并伴随'page verification failed, calculated checksum X but expected Y'。2. 存储硬件SMART所有指标正常，无重分配扇区、读写错误率升高等现象。3. 对磁盘进行块设备级读写测试未复现错误。4. 主DN日志在对应时间段无I/O错误记录，表明错误可能发生在数据传输或备端写入环节，符合静默错误特征。

### 修复措施

由于是静默错误且仅影响备DN的少数页面，采用从主DN重建备副本的方式恢复。在集群管理页面上将问题备DN下线，然后使用gs_basebackup从当前健康的主DN（需先通过故障切换在其他健康节点上拉起主DN）重新构建一个全新的备DN数据目录，并重新加入集群。

**修复操作**:

- 通过CM界面或cm_ctl命令将损坏的备DN节点下线。
- 在新的物理节点上，使用`gs_basebackup -h <primary_ip> -p <port> -D /new_standby_data -U replica`从主DN拉取全量备份。
- 配置新节点的postgresql.conf和pg_hba.conf，然后使用`gs_ctl start -D /new_standby_data -Z datanode`启动为新备DN。
- 通过cm_ctl工具将新备DN加入集群，并验证数据同步状态。
