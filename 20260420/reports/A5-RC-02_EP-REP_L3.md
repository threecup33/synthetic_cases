# 容灾倒换脚本参数错误导致主备复制中断与集群降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_6002, dn_6003)`
  - `replconninfo1` = `localhost=192.168.1.101 localport=26001 localheartbeatport=26002 remotehost=192.168.1.102 remoteport=26001 remoteheartbeatport=26002`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-02** → **OB-035**: 容灾倒换脚本中错误配置了备库的复制连接参数（如replconninfo），导致主库的WAL sender进程无法与备库建立或维持稳定的复制连接，从而频繁断开。
- **OB-035** → **OB-044**: WAL sender进程的持续断开被集群管理组件（CM）感知，CM误判主库异常，触发了选主流程。但由于备库也因配置问题无法正常参与，选主流程无法选出新的主节点。
- **OB-044** → **OB-043**: 选主流程长时间未完成，导致集群无法形成有效多数派，CM将集群状态标记为降级运行，部分服务受限。
- **OB-043** → **OB-055**: 在降级状态下，CM尝试提升一个备DN为主DN以恢复服务。但该备DN因接收到的复制参数错误，其WAL receiver进程无法正常工作，导致其数据落后且状态不健康，因此拒绝CM发起的接管请求。
- **OB-055** → **OB-034**: 备DN拒绝接管后，主备复制关系实际上已中断。虽然旧的WAL sender进程可能间歇性尝试重连，但无法成功，导致sent_lsn不再增长，而备库的replay_lsn停滞，从监控视角看复制延迟持续线性升高。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA使用 `ping` 和 `traceroute` 命令检查主备节点间网络，确认网络连通性正常，无丢包和延迟异常。同时，检查操作系统防火墙规则和 GaussDB 的 `pg_hba.conf` 配置，确认复制所需的端口和IP访问权限均正确，排除了网络层中断的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产集群（一主两备）中，备DN_6002与主DN_6001间的复制延迟持续升高，已超过10分钟，且延迟值不断增长。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主DN_6001节点，首先检查复制状态。使用gsql连接数据库，查询 `pg_stat_replication` 视图，发现到备DN_6002的WAL sender进程状态为 `startup` 或频繁在 `startup` 与 `catchup` 间切换，`state` 不稳定，且 `sent_lsn` 长时间不更新。同时，CM管理界面显示集群状态异常。

**观察到的现象**: OB-035, OB-043

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name='dn_6002';"
```

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /gaussdb/data/dn_6001/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E 'sender|startup|terminating'
```

**关键发现**: 1. `pg_stat_replication` 中对应备DN_6002的行，state字段异常，sent_lsn停滞。2. CM查询结果显示集群状态为“Degraded”。3. 主DN日志中出现大量“FATAL: terminating wal sender process due to replication timeout”或“could not connect to the primary server: invalid connection info string”的错误。

**考虑的假设**: A5-RC-01, A5-RC-02
**排除的假设**: A5-RC-01 (通过检查网络和基础连接配置排除)

### 根因确认 [T+30m]

排除网络问题后，DBA怀疑是复制配置问题。检查主DN的 `postgresql.conf` 中 `replconninfo` 配置，发现指向备DN_6002的配置项中 `remotehost` 的IP地址被错误地配置为了一个不存在的地址（如192.168.1.103）。经与运维团队核实，该错误配置源于前一天晚上执行的容灾演练倒换脚本。该脚本在修改复制配置以模拟切换时，错误地写入了测试环境的IP，且脚本执行后未进行有效性校验。

**确认根因**: A5-RC-02
**证据**: 1. 主DN配置文件 `postgresql.conf` 中 `replconninfo` 参数包含错误的备库IP。2. 与变更记录核对，确认该配置变更是由自动化倒换脚本 `/opt/scripts/failover_test.sh` 在特定时间点执行。3. 检查该脚本，发现其中硬编码了错误的IP变量 `STANDBY_IP='192.168.1.103'`，而实际的备DN_6002 IP应为192.168.1.102。CM日志也显示因复制中断触发了选主，但因备库状态异常导致流程未完成。

### 修复措施

1. 立即停止错误的倒换脚本后续计划任务。2. 手动更正主DN_6001的 `postgresql.conf` 中的 `replconninfo` 参数，将 `remotehost` 修正为正确的备DN_6002 IP (192.168.1.102)。3. 执行 `gs_ctl reload -D /gaussdb/data/dn_6001` 重载配置。4. 观察 `pg_stat_replication`，确认WAL sender进程状态恢复为 `streaming`，sent_lsn开始推进。5. 在CM界面确认集群状态从“Degraded”恢复为“Normal”。6. 修订倒换脚本，增加配置修改后的连接测试和参数校验步骤。

**修复操作**:

- 停止错误脚本
- 修正replconninfo配置
- 重载数据库配置
- 验证复制状态恢复
- 修复自动化脚本
