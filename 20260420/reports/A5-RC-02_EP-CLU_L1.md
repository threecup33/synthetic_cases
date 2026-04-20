# 容灾倒换因备库同步模式配置错误导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 2(dn_6001, dn_6002, dn_6003)`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 容灾倒换脚本中错误地将备DN的同步模式配置为‘最大保护’模式（synchronous_commit = remote_apply），并要求所有备DN同步确认。当主DN故障触发倒换时，备DN因无法满足所有同步要求而拒绝提升为主DN。
- **OB-055** → **OB-041**: 由于所有备DN均拒绝接管，集群中没有任何一个DN能够提供读写服务，导致整个集群进入不可用状态，所有客户端连接请求均失败。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群不可用告警。DBA尝试通过gsql连接任意CN节点均失败，返回连接被拒绝错误。集群管理界面显示集群状态为‘不可用’。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录到集群管理节点，使用cm_ctl工具检查集群状态。发现所有DN节点进程均存在，但主DN（dn_6001）状态显示为‘Down’，且没有新的主DN被选举出来。进一步检查备DN日志，发现大量拒绝接管的错误信息。

**观察到的现象**: OB-055, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check -B
```

```sql
tail -100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl query显示集群无主DN，状态为‘Unavailable’。备DN（dn_6002）日志显示：‘FATAL: cannot promote standby because synchronous replication is enabled and no synchronous standby is connected’ 以及 ‘LOG: rejecting promotion request due to synchronous replication requirements not met’。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-02
**排除的假设**: A5-RC-01（容灾网络中断）：检查网络连通性，主备DN间网络正常，ping和端口检测均无异常。, A5-RC-03（备集群数据未追齐）：查询备DN的replay_lsn和sent_lsn，发现两者一致，数据已同步完成。

### 根因确认 [T+20m]

DBA检查触发倒换前执行的容灾演练脚本。发现脚本中在模拟主DN故障前，错误地通过gs_guc reload命令修改了所有DN的synchronous_commit参数为‘remote_apply’，并设置了不匹配当前拓扑的synchronous_standby_names。这导致故障发生后，备DN因无法满足强同步条件而拒绝接管。

**确认根因**: A5-RC-02
**证据**: 在运维操作记录中找到了执行失败的倒换脚本片段：`gs_guc reload -Z datanode -N all -I all -c "synchronous_commit=remote_apply"` 和 `gs_guc reload -Z datanode -N all -I all -c "synchronous_standby_names='ANY 3(dn_6001, dn_6002, dn_6003)'"`。而当时集群实际只有两个健康的备DN（dn_6002, dn_6003），无法满足‘3个同步备’的要求。使用gsql连接备DN验证当前配置：`show synchronous_commit;` 返回 `remote_apply`。

### 修复措施

紧急修改备DN的同步配置，使其满足提升条件，然后手动触发提升。

**修复操作**:

- 1. 登录到其中一个备DN（dn_6002），使用gs_guc set命令将synchronous_commit修改为‘local’：`gs_guc set -Z datanode -N dn_host_02 -D /gaussdb/data/dn_6002 -c 'synchronous_commit=local'`。
- 2. 重启该DN实例使配置生效：`cm_ctl restart -n dn_6002`。
- 3. 待dn_6002启动后，使用cm_ctl手动将其提升为主DN：`cm_ctl switchover -n dn_6002`。
- 4. 验证集群状态恢复：`cm_ctl query -Cvid` 显示dn_6002为Primary，集群状态为‘Normal’。
- 5. 事后审查并修正容灾倒换脚本中的配置逻辑，确保参数修改符合当前集群拓扑和容灾SLA要求。
