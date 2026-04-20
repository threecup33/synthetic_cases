# 分布式GaussDB集群因备DN磁盘故障导致降级运行与复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_connections` = `1000`
  - `wal_keep_segments` = `1024`
  - `replication_type` = `1主2备`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: 备DN（Standby DN）所在节点的磁盘发生物理故障（如坏道），导致数据库进程在尝试读写数据文件或WAL日志时遭遇I/O错误，进程崩溃退出。
- **OB-056** → **OB-039**: 备DN进程异常退出后，集群管理器（CM）无法通过心跳机制检测到该DN的存活状态，导致连续多次心跳探测超时。
- **OB-039** → **OB-040**: CM在连续心跳超时后，根据集群仲裁规则，判定该备DN节点已下线，并更新集群状态信息。
- **OB-040** → **OB-043**: 由于是少数派（例如3副本中的1个）DN故障，集群未丧失多数派，因此CM将集群状态切换为降级运行（Degraded），允许剩余DN继续提供服务，但数据冗余度降低。
- **OB-043** → **OB-034**: 集群降级后，故障的备DN不再接收和回放主DN发送的WAL日志。主DN的WAL发送进程（wal sender）会持续尝试连接失败的备DN，但连接失败。虽然主库业务不受影响，但监控系统检测到主备复制链路中断，复制延迟指标（sent_lsn - replay_lsn）持续增长并告警。

## 误导假设

### 假设 1: A2-RC-03 — 少数派DN网络中断

- 支持该假设的 OB: OB-039, OB-040, OB-043, OB-034
- 排除证据: DBA登录故障备DN所在物理节点，使用 `ping` 和 `ss -ant` 命令检查网络连通性和端口监听，发现网络正常，且数据库监听端口（如`5432`）处于LISTEN状态。进一步检查CM日志（`/var/log/cm/cm_agent-xxx.log`），发现日志中记录的是与备DN进程通信失败，而非网络连接超时。同时，检查操作系统日志（`/var/log/messages`）发现大量磁盘I/O错误记录，如 `blk_update_request: I/O error`，指向存储设备故障，而非网络问题。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控平台告警，显示生产集群 `prod-cluster` 的主备复制延迟持续升高，已超过阈值30分钟。告警详情显示，DN组 `group_1` 中备DN `dn_1_standby` 的 `replay_lsn` 停滞不前。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先通过gsql连接主CN，查询集群状态和复制情况。

**观察到的现象**: OB-040, OB-043

**执行的命令**:

```sql
gsql -h cn_primary -p 25308 -d postgres -c "SELECT * FROM pgxc_get_senders_catchup_time;"
```

```sql
gsql -h cn_primary -p 25308 -d postgres -c "SELECT node_name, node_type, status FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 查询显示 `dn_1_standby` 的状态为 `Down`，其对应的 `wal sender` 进程状态为 `NULL`。`cm_ctl query` 命令确认集群状态为 `Degraded`。初步怀疑是备DN节点故障。考虑到网络是常见故障点，DBA先假设是网络中断（A2-RC-03）。

**考虑的假设**: A2-RC-03

### 排查过程 [T+15m]

DBA SSH登录到备DN `dn_1_standby` 所在物理主机进行排查。首先检查网络和进程。

**观察到的现象**: OB-056

**执行的命令**:

```sql
ping -c 4 dn_1_primary_ip
```

```sql
ss -ant | grep :25308
```

```sql
ps -ef | grep gaussdb | grep dn_1
```

```sql
tail -100 /var/log/cm/cm_agent-xxx.log | grep -i 'dn_1'
```

```sql
tail -50 /var/log/messages
```

**关键发现**: 网络ping测试正常，数据库端口25308在监听。但未找到 `dn_1` 的gaussdb进程。CM Agent日志显示多次尝试与 `dn_1` 进程通信失败。关键发现：操作系统日志 `/var/log/messages` 中存在大量关于 `/dev/sdb1`（数据盘）的I/O错误日志，如 `end_request: I/O error, dev sdb, sector xxxxx`。这强烈指向磁盘硬件故障，而非网络问题。

**考虑的假设**: A2-RC-02, A2-RC-03
**排除的假设**: A2-RC-03

### 根因确认 [T+25m]

基于操作系统日志的磁盘I/O错误，DBA进一步使用 `smartctl` 工具确认磁盘健康状态，并尝试手动启动备DN进程以观察错误信息。

**执行的命令**:

```sql
smartctl -a /dev/sdb
```

```sql
cd /gaussdb/data/dn1; gs_ctl start -D . -Z datanode -M standby 2>&1 | head -20
```

**确认根因**: A2-RC-02
**证据**: 1. `smartctl` 输出显示磁盘 `/dev/sdb` 的 `Reallocated_Sector_Ct` 和 `Current_Pending_Sector` 属性值严重超标，SMART状态为 `FAILED`，确认为磁盘硬件故障。2. 手动启动备DN进程立即失败，日志报错 `could not open file "/gaussdb/data/dn1/base/xxxx/xxxx": Input/output error`，直接证明了数据文件因磁盘故障无法读取，导致进程启动失败。结合CM之前记录的心跳超时（OB-039），完整的因果链被确认。

### 修复措施

由于是少数派DN故障，集群处于降级运行状态，业务在主DN上仍可正常运行。修复需要更换故障磁盘并重建备DN。

**修复操作**:

- 1. 联系基础设施团队，对主机 `host_dn1_standby` 的 `/dev/sdb` 磁盘进行热更换或整机替换。
- 2. 在新磁盘上创建文件系统并挂载至原数据目录 `/gaussdb/data`。
- 3. 使用 `gs_basebackup` 从当前主DN `dn_1_primary` 拉取全量备份进行数据重建：`gs_basebackup -h dn_1_primary_ip -p 25308 -D /gaussdb/data/dn1 -Fp -Xs -P -R -v`。
- 4. 修改重建后目录下的 `postgresql.conf` 和 `pg_hba.conf` 配置，确保与集群一致。
- 5. 启动新的备DN进程：`gs_ctl start -D /gaussdb/data/dn1 -Z datanode -M standby`。
- 6. 通过 `cm_ctl` 或CN查询确认备DN状态恢复为 `Normal`，集群状态恢复为 `Normal`，复制延迟消除。
