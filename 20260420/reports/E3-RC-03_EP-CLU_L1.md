# 运维操作触发备DN磁盘满，导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `data_directory` = `/gaussdb/data/dn1`
  - `wal_log_directory` = `/gaussdb/data/dn1/pg_xlog`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-03** → **OB-024**: 运维操作（如数据导入、创建大表）在目标节点（备DN）上执行，需要写入大量数据文件，导致数据目录所在磁盘分区使用率迅速超过95%的告警阈值。
- **OB-024** → **OB-041**: 磁盘空间耗尽导致备DN进程无法写入新的WAL日志或数据文件，进程异常退出。CM（Cluster Manager）检测到备DN下线后，尝试触发主备切换，但原主DN因网络或资源问题也无法正常提供服务，最终整个集群进入不可用状态，所有客户端连接被拒绝。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，显示GaussDB集群状态为不可用（Unavailable）。应用侧反馈所有数据库连接均失败，报错“could not connect to server”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群状态，确认集群确实处于不可用状态。然后登录各节点，检查数据库进程和关键日志。

**观察到的现象**: OB-024, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 26000 -c "select * from pg_stat_activity;"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
df -h /gaussdb/data
```

**关键发现**: 1. cm_ctl query显示集群状态为“Unavailable”，备DN（dn2）状态为“Down”。2. 在主DN（dn1）上执行gsql连接失败。3. 查看备DN（dn2）的数据库日志，发现大量“could not write to file "/gaussdb/data/dn1/base/...": No space left on device”错误，随后进程退出。4. 检查备DN（dn2）的磁盘空间，发现数据目录所在分区使用率为100%。

**考虑的假设**: A1-RC-03, A2-RC-02, E3-RC-03
**排除的假设**: A1-RC-03：存储介质硬件故障。排除原因：检查磁盘SMART信息（smartctl -a /dev/sdX）无异常，且主DN磁盘正常。, A2-RC-02：少数派DN磁盘故障。排除原因：磁盘硬件本身无报错，问题表现为空间耗尽，属于资源问题而非物理故障。

### 根因确认 [T+15m]

进一步排查磁盘空间被占用的原因。结合运维操作记录，发现在告警前约30分钟，在备DN所在节点执行了一个大规模的数据恢复操作（gs_restore）。

**确认根因**: E3-RC-03
**证据**: 1. 运维记录显示执行了命令 `gs_restore -d mydb -p 26000 -U myuser /backup/large_dump.dmp`，目标正是备DN所在的实例。2. 检查`/gaussdb/data/dn1`目录大小，发现`base`子目录（存储表数据）异常巨大。3. 在清理部分空间后，尝试启动备DN进程成功，但集群仍需要修复。确认根因为运维操作（gs_restore）前未检查目标节点磁盘剩余空间，操作过程中写满磁盘导致DN进程崩溃。

### 修复措施

清理磁盘空间，恢复集群服务，并优化运维流程。

**修复操作**:

- 1. 在备DN节点，清理旧的日志文件和不必要的临时文件，释放部分磁盘空间。
- 2. 使用`cm_ctl start -n dn2`启动备DN进程。
- 3. 使用`cm_ctl switchover -n dn2`或等待CM自动完成主备恢复（视情况而定）。
- 4. 验证集群状态恢复为“Normal”。
- 5. 制定运维规范：在执行任何可能占用大量磁盘空间的操作（如gs_restore, 大批量导入）前，必须检查目标节点的磁盘使用率，并确保有足够的预留空间。
