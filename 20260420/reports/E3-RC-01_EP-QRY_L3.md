# 在线扩容因环境检查缺失致DN启动失败引发集群降级与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 8
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_workers` = `512`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-01** → **OB-056**: 运维人员执行在线扩容操作，在添加新DN节点前，脚本会检查目标主机环境。由于检查脚本逻辑缺陷，未正确验证目标主机上是否存在残留的旧GaussDB数据目录，导致新DN进程启动时因端口/数据目录冲突而立即异常退出。
- **OB-056** → **OB-040**: 新添加的DN进程反复启动失败并退出，CM（Cluster Manager）组件通过心跳检测到该DN节点持续无法响应，判定其下线，并更新集群状态。
- **OB-040** → **OB-043**: 在分布式集群中，当部分DN节点下线后，集群为了保证数据一致性，会自动进入降级运行状态。此时，涉及下线DN所存储数据分片的查询将无法执行，集群整体可用性降低。
- **OB-043** → **OB-005**: 应用发起的查询如果路由到了包含下线DN数据分片的CN节点，该CN会尝试连接所有相关DN。由于部分DN不可用，CN会一直等待这些DN的响应或超时，导致查询语句长时间处于‘running’状态，无法返回结果。
- **OB-005** → **OB-004**: 大量查询因等待不可用的DN而挂起，不仅自身无法完成，还阻塞了连接池线程。后续到达的查询要么同样被挂起，要么需要等待更长时间才能获取到执行资源，最终从应用视角观察到的就是整体查询响应时间异常升高和大量超时。

## 误导假设

### 假设 1: E3-RC-02 — 网络中断致运维操作中断

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: DBA使用 `cm_ctl query` 查看集群状态，发现只有新扩容的DN状态异常，其他节点间网络通信正常。进一步使用 `ping` 和 `ssh` 测试新节点主机网络连通性均成功，且通过 `gsql -h <新节点IP>` 可以连接到该主机上残留的旧实例（非目标集群），证明网络层无中断，问题出在进程层面。

## 诊断过程

### 告警触发 [T+0m]

监控系统显示核心业务数据库的P99查询响应时间从平均50ms飙升至5秒以上，应用日志中出现大量数据库查询超时告警。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录到集群，首先检查当前活跃会话和慢查询。发现大量查询状态为‘active’，但执行时间远超正常范围。同时，尝试执行一个简单的跨DN表查询也异常缓慢。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start;"
```

```sql
gsql -d mydb -c "SELECT count(*) FROM distributed_table;"
```

**关键发现**: `pg_stat_activity` 显示许多查询长时间处于‘active’状态但无进展。简单count查询也卡住。初步怀疑有DN节点异常。

**考虑的假设**: E3-RC-02, A1-RC-01
**排除的假设**: A1-RC-01: 检查各DN节点内存使用（`top`命令）和CM告警日志，未发现OOM或内存超限的迹象。

### 排查过程 [T+15m]

使用集群管理工具检查整体状态，发现集群处于降级模式，且有一个新扩容的DN节点状态为‘Down’。联想到半小时前刚执行过在线扩容操作。

**观察到的现象**: OB-043, OB-040, OB-056

**执行的命令**:

```sql
cm_ctl query
```

```sql
cm_ctl check
```

```sql
ssh new_dn_host "ps aux | grep gaussdb"
```

**关键发现**: `cm_ctl query` 输出显示集群状态为“Degraded”，新节点 `dn_8` 状态为“Down”。在目标主机上，发现有两个gaussdb进程，一个监听旧端口（残留实例），另一个不断重启失败。

**考虑的假设**: E3-RC-02
**排除的假设**: E3-RC-02: 网络测试正常，可连接残留实例，排除网络中断。

### 根因确认 [T+25m]

审查在线扩容脚本和日志。脚本在安装新DN软件包后，会调用一个 `pre_check.sh` 脚本来检查环境。检查该脚本的日志和代码。

**执行的命令**:

```sql
cat /var/log/gaussdb/scale_out_dn_8.log
```

```sql
cat /opt/gaussdb/scripts/pre_check.sh
```

```sql
ssh new_dn_host "ls -la /data1/gaussdb/data/"
```

**确认根因**: E3-RC-01
**证据**: `pre_check.sh` 日志显示“环境检查通过”。但代码审查发现，其“端口冲突检查”逻辑不完善，只检查了目标端口是否被监听，未检查目标数据目录（`/data1/gaussdb/data/dn`）是否已存在且包含数据文件。实际上，该目录下存在一个残留的旧数据目录（来自之前未清理干净的测试环境）。扩容主脚本基于此“通过”的检查结果，直接启动新DN，新DN进程因数据目录非空且可能包含不兼容的数据文件而启动失败，反复崩溃。

### 修复措施

1. 立即停止扩容脚本。2. 清理新节点上的冲突环境：停止残留旧实例，备份并清空目标数据目录。3. 重新执行扩容流程，并确保 `pre_check.sh` 加入对目标数据目录为空或符合预期的严格检查。4. 扩容成功后，集群自动恢复至“Normal”状态，查询响应时间恢复正常。

**修复操作**:

- pkill -f 'scale_out_script'
- ssh new_dn_host "gs_ctl stop -D /data1/gaussdb/data/old_dn -m fast"
- ssh new_dn_host "rm -rf /data1/gaussdb/data/dn"
- 修改 /opt/gaussdb/scripts/pre_check.sh，增加数据目录有效性检查
- 重新执行已验证的扩容操作步骤
