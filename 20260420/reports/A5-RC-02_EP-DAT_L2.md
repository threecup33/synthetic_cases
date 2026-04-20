# 容灾倒换因脚本配置指向损坏备DN导致集群不可用及数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 9
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_dcf` = `on`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 容灾倒换脚本中，用于指定新主DN的配置项（如`target_dn_id`）指向了一个因硬件故障已损坏的备DN。当CM（Cluster Manager）执行脚本触发倒换时，该备DN因数据文件损坏，在启动前进行数据页checksum校验失败，无法完成启动流程，因此拒绝接管成为主DN。
- **OB-055** → **OB-041**: 在分布式GaussDB集群中，一个分片（Shard）的多数派DN必须在线才能提供读写服务。由于配置错误的倒换脚本导致该分片唯一健康的备DN拒绝接管，而原主DN已在倒换流程中被停止，导致该分片所有DN均不可用。CM检测到该分片无可用DN，判定集群进入不可用状态，停止所有CN节点的服务。
- **OB-041** → **OB-048**: 集群进入不可用状态后，运维人员尝试手动启动被脚本错误指定的备DN以恢复服务。在启动过程中，数据库进程会读取数据文件并校验页面checksum，此时发现了之前因硬件静默错误（silent corruption）导致的数据页损坏，从而在启动日志中报出checksum校验失败的错误。这是DBA在故障排查时最先观察到的具体错误现象。

## 诊断过程

### 告警触发 [T+0m]

夜间容灾演练，执行倒换脚本后，监控显示业务全部中断。DBA登录备集群环境，尝试手动启动其中一个分片（Shard 1）的备DN（dn_6002_6003）以排查问题，启动失败并在`pg_log/postgresql-2024-10-01_03*.log`日志中看到大量'incorrect checksum in block'错误。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先检查集群状态和倒换过程。发现整个集群状态异常，Shard 1无主DN。检查CM日志和倒换脚本日志。

**观察到的现象**: OB-041, OB-055

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_catalog.pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /var/log/cm/cm_agent.log
```

```sql
cat /opt/scripts/disaster_recovery/switchover.log | grep -A5 -B5 'dn_6002_6003'
```

**关键发现**: 1. `cm_ctl query`显示集群状态为`Unavailable`。2. CM日志显示在倒换过程中，尝试提升`dn_6002_6003`为主DN失败，该节点状态持续为`Down`。3. 倒换脚本日志显示其配置的`TARGET_STANDBY_ID=dn_6002_6003`。4. 查询`pgxc_node`发现`dn_6002_6003`的`nodeisprimary`为`f`，`nodeishealthy`也为`f`。

**考虑的假设**: A5-RC-03, A5-RC-04, A5-RC-02
**排除的假设**: A5-RC-03（备集群数据未追齐主集群）：检查`gs_ctl querybuild`和WAL LSN，确认在倒换前该备DN与主DN的同步差距很小，在合理范围内，排除。, A5-RC-04（倒换时主集群未完全停止）：检查原主DN（dn_6001_6002）进程已不存在，且CM日志显示其被正常停止，排除。

### 根因确认 [T+45m]

深入分析为何`dn_6002_6003`无法启动。结合启动时的checksum错误，怀疑该节点数据文件本身已损坏。检查该节点历史监控和硬件日志。

**确认根因**: A5-RC-02
**证据**: 1. 检查`dn_6002_6003`所在服务器的`/var/log/messages`，发现倒换前一天有磁盘SMART错误告警，但未引起注意。2. 倒换脚本`/opt/scripts/disaster_recovery/switchover.conf`中硬编码了`TARGET_STANDBY_ID=dn_6002_6003`。3. 该配置在演练前未根据各备DN的健康状态进行动态更新或校验，导致脚本强制指定了一个已有潜在硬件问题、数据页已损坏的备DN作为倒换目标。这是集群倒换失败并最终观察到数据页checksum错误的根本原因。

### 修复措施

修复损坏的数据文件，并修正倒换脚本逻辑。

**修复操作**:

- 从其他健康副本（如另一备DN）使用`gs_basebackup`重建损坏的`dn_6002_6003`节点数据目录。
- 修改倒换脚本，增加前置健康检查逻辑：通过`cm_ctl query`或直接查询`pg_catalog.pgxc_node`视图，自动选择状态为`Normal`且同步延迟最小的备DN作为倒换目标，移除硬编码配置。
- 在CM配置中增加对DN节点底层硬件监控的联动，当检测到磁盘故障时自动将节点标记为不可用。
- 启动修复后的`dn_6002_6003`，待其同步完成后，由CM重新执行选主流程，恢复Shard 1服务。
