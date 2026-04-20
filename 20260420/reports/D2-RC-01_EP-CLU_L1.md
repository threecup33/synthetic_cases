# 主DN因数据页损坏崩溃导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `data_checksums` = `on`
  - `enable_double_write` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-01** → **OB-048**: 存储介质（如SSD/HDD）发生物理损坏，导致写入或读取的数据页内容与校验和不符，数据库进程在访问该页时触发checksum校验失败错误。
- **OB-048** → **OB-041**: 当DN进程在启动或运行中访问到损坏的数据页并触发checksum错误时，进程会因无法继续安全运行而异常退出（OB-056）。CM（Cluster Manager）检测到DN下线（OB-040），若该DN为主DN，集群将因无法选出新的主节点而进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为不可用。通过gsql连接任意CN或主DN均失败，业务应用完全中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到任一数据库节点，使用cm_ctl工具检查集群状态。发现主DN（node1）状态为Down，备DN（node2, node3）状态正常但集群无主。检查主DN的数据库日志（pg_log）。

**观察到的现象**: OB-040, OB-048, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

**关键发现**: cm_ctl显示集群状态为'Unavailable'，主DN node1状态为'Down'。数据库日志中在故障时间点附近发现大量PANIC级别错误，核心信息为："invalid page in block 12345 of relation base/16384/54321" 和 "page verification failed, calculated checksum XXXX but expected YYYY"。

**考虑的假设**: A1-RC-03, D2-RC-01, D2-RC-04
**排除的假设**: A1-RC-03 (存储介质硬件故障): 日志明确指向特定数据页校验失败，而非广泛的I/O错误或设备不可用，需进一步定位。, D2-RC-04 (存储层静默错误): 由于数据库配置了data_checksums=on，错误被主动检测并报告，不符合'静默'特征。

### 根因确认 [T+25m]

尝试在主DN节点上以单用户模式启动数据库以获取更详细信息，并检查操作系统硬件日志。

**确认根因**: D2-RC-01
**证据**: 1. 使用gs_ctl单用户模式启动失败，错误信息同样指向数据文件特定块的校验和错误。
2. 检查操作系统日志（/var/log/messages）发现，在数据库报错前后，有来自存储控制器或磁盘的S.M.A.R.T.预警或I/O错误日志，例如"sdX: read error, sector ZZZZZZ"。
3. 结合数据库日志中反复出现的、针对同一固定数据页的checksum失败信息，确认是底层存储硬件故障导致该数据页物理损坏，进而引发数据库进程崩溃。

### 修复措施

由于主DN数据文件损坏且集群有正常备DN，采取故障切换与数据修复结合的方式。

**修复操作**:

- 1. 确认备DN数据同步状态：使用gsql连接备DN，查询`select * from pg_stat_get_wal_receiver();` 和 `select * from pg_stat_replication;` (在主DN故障前)，确认备库数据已基本同步。
- 2. 执行强制切换：使用cm_ctl执行switchover或failover，将其中一个健康的备DN（如node2）提升为新的主DN。命令：`cm_ctl switchover -D /gaussdb/data/dn2`。
- 3. 修复损坏的旧主DN：将故障节点node1从集群中移除。更换故障硬盘后，使用gs_basebackup从新主DN进行全量重建，然后重新加入集群作为新备DN。命令：`gs_basebackup -D /gaussdb/data/dn1_new -h <new_primary_ip> -p <port> -U replication`，然后修改配置文件并启动。
- 4. 对损坏数据页涉及的业务表，在业务低峰期进行数据一致性校验（如使用应用层比对或逻辑导出导入）。
