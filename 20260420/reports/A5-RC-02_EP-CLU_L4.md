# 容灾倒换因脚本参数配置错误与CN配置错误导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `recovery_min_apply_delay` = `24h`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 容灾倒换脚本中错误地将备DN的`recovery_min_apply_delay`参数设置为一个极大值（如24h），导致备DN在收到主DN故障信号后，因配置限制而拒绝立即接管主角色。
- **A4-RC-04** → **OB-039**: CN节点的`pg_hba.conf`配置错误，错误地拒绝了来自DN节点的连接请求，导致CN与DN之间的心跳检测连接失败，CM误判为DN失联。
- **OB-055** → **OB-044**: 备DN拒绝接管，导致CM发起的选主流程无法选出新的主DN，选主流程卡住，无法完成。
- **OB-039** → **OB-040**: CM连续检测到多个DN心跳超时，根据集群仲裁规则，CM将这些DN标记为下线状态。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，导致整个集群在故障期间没有有效的主DN，进入无主状态。
- **OB-040** → **OB-045**: CM检测到多数派DN下线，集群无法维持法定多数，进一步加剧了无主状态。
- **OB-045** → **OB-042**: 集群处于无主状态，CN无法连接到可用的主DN处理事务，因此拒绝所有新的客户端连接请求。
- **OB-042** → **OB-041**: 客户端连接全部被拒绝，业务完全中断，集群对外表现为不可用状态。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA检查主备集群间的网络状态（ping, traceroute）和复制连接。使用`gsql`在主集群查询`pg_stat_replication`视图，显示备集群的WAL sender进程状态为`streaming`，`sent_lsn`与`flush_lsn`差值很小，且`pg_current_xlog_location()`与备库`pg_last_xlog_replay_location()`的差距在正常范围内，排除了网络中断导致数据未同步的假设。

### 假设 2: A5-RC-03 — 备集群数据未追齐主集群

- 支持该假设的 OB: OB-034
- 排除证据: DBA在触发倒换前，已通过监控确认备集群的复制延迟（`replay_lag`）一直保持在秒级。通过`gsql`在备库执行`select pg_last_xlog_replay_location(), pg_last_xlog_receive_location();`并与主库的`pg_current_xlog_location()`对比，确认WAL日志已完全接收并回放，备库数据与主库基本一致，排除了数据未追齐的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群不可用”告警。业务应用大量报错，提示数据库连接失败。DBA尝试通过gsql连接任意CN节点，均返回“无法连接到服务器”或“连接被拒绝”错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过运维管理节点，使用cm_ctl工具检查集群状态。发现集群状态异常，显示部分DN下线，且无主DN。同时，尝试通过CN连接时确认连接被拒绝。初步怀疑是网络分区或主DN故障导致的选主问题。

**观察到的现象**: OB-040, OB-042, OB-045

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h cn1 -p 5432 -U monitor -d postgres -c "select 1;"
```

**关键发现**: `cm_ctl query`输出显示集群状态为“Unavailable”，DN1、DN2状态为“Down”，且无节点显示为“Primary”。gsql连接CN失败。

**考虑的假设**: A5-RC-01, A3-RC-01
**排除的假设**: A3-RC-01 (网络抖动致选主超时)：检查CM和DN节点间的网络延迟和丢包率，均在正常阈值内，且故障持续时间远超选主超时时间。

### 排查过程 [T+20m]

深入分析CM日志（`/var/log/cm/cm_agent-xxx.log`）和DN日志（`/var/log/gaussdb/xxx/pg_log/postgresql-xxx.log`）。发现CM日志显示在触发容灾倒换流程后，尝试提升备DN为主时失败。备DN日志显示拒绝提升，并提示“recovery is paused”。同时，CM日志还显示在故障发生前，出现了来自CN的关于DN心跳超时的告警。

**观察到的现象**: OB-055, OB-039

**执行的命令**:

```sql
tail -100 /var/log/cm/cm_agent.log | grep -E "failover|switchover|promote"
```

```sql
ssh dn_standby "grep -A5 -B5 'recovery is paused' /var/log/gaussdb/datanode1/pg_log/postgresql-$(date +%Y-%m-%d).log"
```

**关键发现**: CM日志显示倒换命令已发出，但备DN提升失败。备DN日志明确记录“recovery is paused”。CM日志中还有大量“heartbeat from DNx timeout”记录。

**考虑的假设**: A5-RC-03, A5-RC-01
**排除的假设**: A5-RC-01，A5-RC-03 (见red_herrings部分)

### 根因确认 [T+35m]

针对“recovery is paused”线索，DBA登录备DN节点，检查其恢复配置。发现`recovery_min_apply_delay`参数被设置为24小时。同时，检查CN节点的`pg_hba.conf`，发现其中针对DN IP段的认证方法被误配置为`reject`。

**执行的命令**:

```sql
ssh dn_standby "gsql -p 5433 -c 'show recovery_min_apply_delay;'"
```

**确认根因**: A5-RC-02, A4-RC-04
**证据**: 1. 备DN上`recovery_min_apply_delay = 24h`，此参数由自动化容灾倒换脚本在准备阶段错误设置，导致备库在需要接管时因延迟应用而拒绝提升。2. CN节点的`pg_hba.conf`中存在错误行：`host all all dn_ip_range reject`，这阻断了CN与DN之间的心跳检测连接，导致CM误判DN失联，触发了不必要的故障转移流程。两个根因共同作用导致集群不可用。

### 修复措施

1. 紧急修复：首先在备DN上执行`gs_guc reload -D /gaussdb/data/datanode1 -c 'recovery_min_apply_delay=0'`，解除恢复延迟。2. 修正CN节点的`pg_hba.conf`文件，将错误的`reject`行改为正确的`sha256`认证并指定合法用户。3. 手动执行`cm_ctl switchover -n <备DN节点ID>`，成功完成主备切换。4. 业务验证恢复后，全面审查并修正容灾倒换自动化脚本中的参数配置逻辑和所有节点的网络访问控制配置。

**修复操作**:

- 修改备DN的recovery_min_apply_delay参数为0并重载配置
- 修正CN节点pg_hba.conf配置并重载
- 通过cm_ctl手动执行切换
- 修复自动化脚本并更新配置库
