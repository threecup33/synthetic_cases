# 容灾倒换引发脑裂，导致数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-04_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-04 — 倒换时主集群未完全停止 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-04 | RC | 倒换时主集群未完全停止 | root_cause |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-04** → **OB-041**: 容灾倒换过程中，运维人员通过 `cm_ctl switchover` 命令触发主备切换，但原主集群（生产环境）的数据库进程（gaussdb）因异常未能完全停止，导致新旧两个主集群同时对外提供读写服务，形成脑裂。集群管理组件（CM）检测到两个活跃的主节点，无法形成多数派共识，判定集群状态为不可用。
- **OB-041** → **OB-048**: 在集群脑裂的不可用状态下，两个“主集群”独立处理写入请求，导致同一数据页（如某表的同一行）在两个节点上被并发修改，产生不同的版本。当运维人员强制停止其中一个节点，并尝试将另一个节点的数据目录（包含已损坏的WAL日志和数据页）作为主库启动时，数据库在恢复过程中读取到因脑裂写入而逻辑不一致的数据页，触发了内置的checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

DBA在完成容灾演练，执行主备倒换并尝试启动新主库后，数据库启动失败。日志文件 `pg_log/postgresql-2024-*.log` 中持续打印 `FATAL` 级别错误，报告数据页 checksum 校验失败，具体信息为：`page verification failed, calculated checksum XXXX but expected YYYY`。数据库实例无法进入就绪状态。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先怀疑是存储硬件故障或备份文件损坏。检查新主库所在服务器的磁盘SMART信息，未发现异常。使用 `gs_basebackup` 从备库重新拉取基础备份并恢复，启动时仍然报同样的checksum错误，排除了单次备份损坏的可能。转而检查集群状态日志。

**观察到的现象**: OB-041

**执行的命令**:

```sql
smartctl -a /dev/sdX
```

```sql
gs_basebackup -D /new/data/dir -h standby_ip -p port -U replica_user
```

```sql
tail -100 /var/log/cm/cm_agent-*.log
```

```sql
tail -200 /gaussdb/data/pg_log/cm*.log
```

**关键发现**: 在集群管理日志（`cm_agent` 和 `cm_server` 日志）中发现，在倒换时间点附近，存在 `switchover` 操作记录，但随后出现了 `instance state conflict` 和 `can not build consensus` 的告警。进一步查询历史操作记录，发现原生产主库的进程在 `switchover` 命令后并未立即退出。

**考虑的假设**: A5-RC-03, D2-RC-01
**排除的假设**: A5-RC-03（备集群数据未追齐主集群）：检查倒换前备库的 `pg_stat_replication`，`replay_lag` 为0，数据已完全同步。, D2-RC-01（硬件故障致数据页损坏）：磁盘SMART检查正常，且从备库拉取全新备份仍失败，指向逻辑错误而非物理损坏。

### 根因确认 [T+45m]

DBA登录原生产环境服务器进行核实。发现原主库的 `gaussdb` 进程依然存在，监听端口仍开放。通过 `gsql` 可以连接并执行简单查询，确认该节点在倒换后未被停止，仍在提供服务。同时，容灾站点的“新主库”也已启动。这证实了在倒换窗口期内，存在两个可写的主节点，发生了脑裂。脑裂期间双方独立写入，导致数据分歧。当强制停止原主库并试图用容灾库的数据启动时，包含了脑裂期间冲突写入的数据页，触发了checksum校验。

**确认根因**: A5-RC-04
**证据**: 1. 原生产主库进程在 `cm_ctl switchover` 命令后依然存活（`ps aux | grep gaussdb`）。2. 集群管理日志显示状态冲突告警。3. Checksum错误的数据页ID，通过 `pageinspect` 扩展查看其LSN和修改时间，对应脑裂发生的时间段。

### 修复措施

1. 立即停止原生产主库和容灾库的所有数据库进程。2. 基于未发生脑裂前的完整物理备份（或从确认未参与脑裂的节点获取备份），使用 `gs_basebackup` 重建容灾库数据目录。3. 修改容灾倒换流程，增加强制检查原主库进程是否完全停止的步骤，例如使用 `cm_ctl query` 确认所有实例状态，并通过脚本循环检测原主库端口和进程是否消失，超时则告警并人工介入。4. 在容灾演练脚本中，原主库停止操作后增加延迟等待，确保WAL完全同步后再启动新主库。

**修复操作**:

- kill -9 <原主gaussdb_pid>
- gs_basebackup -D /gaussdb/data -h <健康备库IP> -p <端口> -U replica_user
- 修改运维脚本，增加 `while ss -tlnp | grep :${OLD_PRIMARY_PORT}; do sleep 2; done` 检查
