# CN节点max_connections配置错误导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `cmserver_ha_connect_timeout` = `2s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-04** → **OB-040**: CN节点上错误的 `max_connections` 配置（例如设置为 0 或极小值）导致CN进程启动失败或拒绝所有客户端连接。CM（Cluster Manager）通过心跳机制检测CN节点状态，当CN进程无法正常启动或响应时，CM会将其判定为故障节点。由于CN是分布式集群的协调节点，其故障会影响CM对整个集群状态的判断，CM可能误判为相关DN（Data Node）也出现通信问题，从而报告DN下线。
- **OB-040** → **OB-043**: CM检测到DN下线后，会触发集群状态切换。如果下线的DN数量未超过多数派，集群会进入降级运行状态，以保护数据一致性。此时，部分数据分片可能不可用，导致涉及这些分片的查询失败或超时。
- **OB-043** → **OB-041**: 在降级状态下，业务应用持续尝试连接和查询。由于CN节点本身因配置错误而无法提供服务（进程未启动或拒绝连接），客户端无法通过任何CN连接到集群。从客户端视角看，整个集群表现为完全不可用，所有连接请求均被拒绝或超时，集群状态从降级进一步恶化为用户感知的不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。所有业务应用均报告无法连接到数据库，连接超时。CM管理界面显示集群状态异常。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群整体状态，发现集群处于降级状态，并显示有DN节点下线。随后尝试通过gsql连接各个CN节点，发现其中一个CN节点（CN1）完全无法连接，而其他CN节点可以连接但执行查询报错，提示部分数据分片不可用。

**观察到的现象**: OB-043, OB-040

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h CN1_IP -p 5432 -d postgres -U omm -W '******' -c '\l'
```

```sql
gsql -h CN2_IP -p 5432 -d postgres -U omm -W '******' -c 'select * from dbe_perf.global_threadpool_status;'
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为 `Degraded`，并报告 DN3 状态为 `Down`。2. 直接连接 CN1 失败，提示 `"could not connect to server: Connection refused"`。3. 连接 CN2 成功，但执行简单查询如 `select 1;` 也失败，报错提示 `"DN[3] is unavailable.`"。检查 CN1 的 GaussDB 进程，发现其未运行。

**考虑的假设**: A4-RC-01, A4-RC-02, A4-RC-03, A4-RC-04
**排除的假设**: A4-RC-01 (CN进程OOM崩溃): 检查系统日志（/var/log/messages）和数据库日志（/gaussdb/data/CN1/pg_log/），未发现OOM Killer记录或进程因内存不足退出的日志。, A4-RC-02 (CN磁盘满致WAL写入失败): 检查CN1节点的磁盘使用率 `df -h`，所有挂载点使用率均低于70%，且数据库日志目录无空间不足错误。, A4-RC-03 (CN与DN连接中断): 从其他正常CN节点可以ping通CN1，且CM能与其他节点通信，初步排除网络分区。故障CN1的进程未启动，非连接中断问题。

### 根因确认 [T+15m]

聚焦于CN1进程为何无法启动。尝试手动启动CN1的GaussDB进程，并观察启动日志。

**确认根因**: A4-RC-04
**证据**: 在CN1节点上执行 `gaussdb -D /gaussdb/data/CN1 --single -p 5432 postgres > /tmp/startup.log 2>&1 &` 并立即查看日志 `tail -f /gaussdb/data/CN1/pg_log/postgresql-*.log`。日志中明确报错：`"FATAL:  invalid value for parameter \"max_connections\": 0"`。检查CN1的配置文件 `postgresql.conf`，发现 `max_connections` 参数被误修改为0。此错误配置导致GaussDB进程在启动阶段参数校验失败，直接退出，从而使CN节点失效。CM因CN1异常而误判其关联的DN状态，最终引发集群状态降级乃至客户端感知的完全不可用。

### 修复措施

修正错误配置，恢复CN节点，重建集群健康状态。

**修复操作**:

- 1. 登录CN1节点，编辑 `/gaussdb/data/CN1/postgresql.conf`，将 `max_connections` 参数修正为正确的值（如1000）。
- 2. 使用 `gs_ctl start -D /gaussdb/data/CN1 -Z coordinator` 启动CN1的GaussDB进程。
- 3. 通过 `cm_ctl query -Cvid` 确认CN1和之前显示下线的DN3状态恢复为 `Normal`，集群状态恢复为 `Normal`。
- 4. 通知业务方验证应用连接和查询功能恢复正常。
- 5. 复盘配置变更流程，加强参数修改前的校验和灰度发布机制。
