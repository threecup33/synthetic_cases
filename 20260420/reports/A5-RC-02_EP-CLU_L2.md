# 容灾倒换因脚本参数错误导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_switchover` = `on`
  - `cmserver_ha_connect_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 容灾倒换脚本中错误配置了备DN的启动参数（如错误的监听端口或数据目录），导致备DN在尝试以主DN身份启动时，因参数不匹配而启动失败，拒绝接管主DN角色。
- **OB-055** → **OB-044**: 备DN拒绝接管，导致集群管理器（CM）无法完成选主流程。CM检测到原主DN已停止，但所有备DN都无法成功提升为主，选主流程卡在等待新主就绪的阶段，无法完成。
- **OB-044** → **OB-041**: 选主流程长时间未完成，导致整个集群（或该分片）没有可用的主DN来提供读写服务。CM将集群状态标记为不可用，并阻止客户端连接，以防止数据不一致。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产集群状态为“不可用”。所有业务应用连接数据库均报错“FATAL: the database system is not accepting connections”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录到任一CN节点，使用cm_ctl工具检查集群状态。发现集群状态为“Unavailable”。进一步查询CM日志和DN状态，发现其中一个分片（shard）的原主DN（dn_6001）状态为“Down”，其两个备DN（dn_6002, dn_6003）状态为“Standby”，但该分片无主DN。尝试手动执行switchover命令也失败。

**观察到的现象**: OB-044, OB-055

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl query -cvd
```

```sql
tail -100 /gaussdb/app/log/cm/cm_agent-*.log
```

```sql
gsql -p 25308 -d postgres -c "select node_name, node_type, node_host, node_port, state, sender_sent_location, receiver_replay_location from pgxc_node;"
```

**关键发现**: 1. 集群整体状态为“Unavailable”。2. 分片1（dn_6001/6002/6003）中，dn_6001为Down，dn_6002和dn_6003为Standby，该分片无Primary角色。3. CM日志显示，在触发容灾倒换后，尝试将dn_6002提升为主时失败，错误日志包含“failed to start datanode”。

**考虑的假设**: A5-RC-03, A5-RC-04, A5-RC-02
**排除的假设**: A5-RC-03（备集群数据未追齐）：检查dn_6002的replay_lsn，发现与dn_6001故障前的sent_lsn一致，数据已同步。, A5-RC-04（主集群未完全停止）：检查原主DN进程，确认已完全停止，端口无监听。

### 根因确认 [T+25m]

聚焦于备DN启动失败的原因。登录到备DN（dn_6002）所在主机，检查其启动日志（pg_log/dbnode-*.log）。发现日志中在尝试以Primary模式启动时，报错“could not create lock file "/gaussdb/data/dn_6001/postmaster.pid": Permission denied”。检查脚本和配置，发现容灾倒换脚本中，在构造备DN启动命令时，错误地将“--datanodeid=6002”写成了“--datanodeid=6001”，导致备DN试图使用原主DN（dn_6001）的数据目录和端口启动，因权限和资源冲突而失败。

**确认根因**: A5-RC-02
**证据**: 在容灾倒换脚本（/gaussdb/script/switchover.sh）中找到关键配置错误行：`start_cmd="gaussdb --datanodeid=6001 ..."`，而该命令是在dn_6002主机上执行的。dn_6002的启动日志明确显示因试图访问`/gaussdb/data/dn_6001/`目录而失败。

### 修复措施

修正倒换脚本中的配置错误，并执行恢复操作。

**修复操作**:

- 1. 编辑 /gaussdb/script/switchover.sh，将启动命令中的 `--datanodeid=6001` 更正为 `--datanodeid=6002`。
- 2. 由于集群处于不可用状态，先通过cm_ctl手动停止整个集群：`cm_ctl stop -a`。
- 3. 使用修正后的脚本，或直接使用正确的命令手动启动dn_6002为主DN：`cm_ctl start -n dn_6002 -D /gaussdb/data/dn_6002 -M primary`。
- 4. 启动集群其他节点：`cm_ctl start -a`。
- 5. 验证集群状态恢复为“Normal”，业务连接和查询正常。
- 6. 对容灾倒换脚本进行全面的代码审查和测试，确保参数传递正确。
