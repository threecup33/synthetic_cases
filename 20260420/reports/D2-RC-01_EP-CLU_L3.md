# 分布式GaussDB集群因磁盘坏块导致数据页损坏引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `data_checksums` = `on`
  - `enable_dcf` = `on`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-01** → **OB-048**: 存储硬件（如磁盘）出现物理故障，导致写入或读取的数据页内容与校验和不匹配，数据库在访问该页时检测到checksum错误。
- **OB-048** → **OB-056**: 当数据库进程（如gaussdb）尝试读取或写入一个checksum失败的数据页时，为了保护数据一致性，进程会主动崩溃（panic），以避免传播损坏的数据，导致DN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过定期心跳检测DN进程状态。DN进程异常退出后，CM无法收到心跳，连续多次超时后，CM会判定该DN节点下线。
- **OB-040** → **OB-055**: CM检测到主DN下线后，会触发主备切换流程，尝试提升备DN为主。但备DN在回放WAL日志或启动过程中，同样需要访问主DN损坏的数据文件（通过流复制同步），导致备DN启动失败或健康检查不通过，从而拒绝接管。
- **OB-055** → **OB-041**: 主DN崩溃，备DN又因数据损坏无法成功接管，导致集群中无可用主节点，整个集群无法提供读写服务，进入不可用状态。

## 误导假设

### 假设 1: D2-RC-02 — 脑裂致主备数据分叉

- 支持该假设的 OB: OB-040, OB-041, OB-055
- 排除证据: 通过检查CM日志（`/var/log/cm/cm_ctl.log`）和数据库日志，未发现网络分区期间存在两个主DN同时活跃的迹象。使用`cm_ctl query -Cvid`查看集群仲裁历史，未记录脑裂事件。备DN拒绝接管的日志明确显示是数据页校验失败，而非与旧主存在数据分歧。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示集群状态为“不可用”。业务应用反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录任意CN节点，使用cm_ctl工具检查集群状态。发现主DN（dn_6001）状态为Down，其对应的备DN（dn_6002）状态为Standby但未成功提升。尝试手动切换失败。检查备DN日志发现启动异常。

**观察到的现象**: OB-040, OB-055, OB-048

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query
```

```sql
gs_ctl failover -D /gaussdb/data/dn_6002
```

```sql
tail -100 /gaussdb/data/dn_6002/pg_log/postgresql-2024-*.log
```

**关键发现**: 集群仲裁历史正常。cm_ctl query显示dn_6001状态为“Down”，dn_6002状态为“Standby Need repair”。手动切换命令报错“the standby cannot become primary”。备DN日志中存在大量“invalid page in block XXX of relation base/XXX/XXX”和“PANIC: could not read block XXX in file "base/XXX/XXX": read only 0 of 8192 bytes”错误。

**考虑的假设**: D2-RC-02, D2-RC-01
**排除的假设**: D2-RC-02 (脑裂致主备数据分叉)：检查CM日志和仲裁历史，未发现脑裂证据；备DN日志错误指向数据页读取失败，而非数据逻辑冲突。

### 根因确认 [T+25m]

进一步分析主DN（dn_6001）的崩溃日志，并检查操作系统磁盘健康状态。确认是底层存储硬件故障导致关键数据页物理损坏。

**确认根因**: D2-RC-01
**证据**: 1. 主DN崩溃日志（`/gaussdb/data/dn_6001/pg_log`）最后记录为“PANIC: page verification failed, calculated checksum XXXX but expected YYYY”，与备DN日志中的文件路径指向同一个数据文件。2. 在操作系统层面对该数据文件所在磁盘（`/dev/sdb`）执行`smartctl -a /dev/sdb`，发现大量“Reallocated_Sector_Ct”和“Current_Pending_Sector”计数激增，确认存在物理坏块。3. 尝试使用`dd`命令读取报错的数据块，操作系统返回I/O错误。

### 修复措施

由于主备DN数据文件均损坏，无法通过常规切换恢复。启动应急预案，从最近的全量备份和归档WAL日志进行数据恢复。

**修复操作**:

- 1. 使用`cm_ctl stop`停止整个故障集群。
- 2. 更换故障磁盘硬件。
- 3. 在新的存储上，使用`gs_basebackup`从归档备份服务器获取基础备份，恢复到dn_6001和dn_6002的数据目录。
- 4. 配置恢复所需的`recovery.conf`文件，指向正确的归档位置。
- 5. 启动备DN（dn_6002）进行WAL回放，追平数据。
- 6. 启动主DN（dn_6001），并验证数据一致性。
- 7. 重新启动CM和CN节点，恢复集群服务。
- 8. 对业务关键表执行`VACUUM VERBOSE ANALYZE`和`CHECKSUM`验证。
