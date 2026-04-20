# 使用高版本运维工具执行主备切换导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-04_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-04 — 版本兼容性问题 |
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
- 数据库版本: GaussDB 5.0.0
- 关键配置:
  - `enable_thread_pool` = `on`
  - `cstore_buffers` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-04 | RC | 版本兼容性问题 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-04** → **OB-040**: 运维人员使用新版本（6.0）的 cm_ctl 工具对运行旧版本（5.0.0）的集群执行主备切换操作。新版本 cm_ctl 工具与旧版本集群管理组件（CM Agent）之间的通信协议或接口存在不兼容，导致切换指令无法被正确解析或执行，CM Agent 进程异常退出，集群管理器（CM）因此检测到该DN节点下线。
- **OB-040** → **OB-041**: 在分布式 GaussDB 集群中，CM 检测到关键 DN 节点下线后，会触发故障仲裁。由于下线的是主DN，且备DN因切换指令失败未能成功接管，导致该分片（Shard）无可用主节点。当多数分片或关键分片无法提供读写服务时，整个集群将进入不可用状态，拒绝所有客户端连接。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控系统告警，提示 GaussDB 集群状态为 'Unavailable'。业务应用反馈所有数据库连接均失败，错误信息为 'could not connect to server: Connection refused'。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA 首先尝试登录任一 CN 节点，使用 gsql 连接本地端口失败。转而使用集群管理工具 cm_ctl 检查集群状态。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
/opt/gaussdb/app/bin/cm_ctl query -Cvid
```

**关键发现**: 命令执行异常，提示 'Failed to connect to CM server'。DBA 登录到部署 CM 的节点，检查 CM 服务日志 /opt/gaussdb/log/cm/cm_agent.log，发现大量关于 DN1（主DN）的 'agent is unhealthy' 和 'DN instance status is unknown' 的错误日志。进一步检查 DN1 节点的 /opt/gaussdb/log/pg_log/postgresql-*.log，发现数据库进程已停止，且在停止前有来自 cm_ctl 的连接和操作记录。

**考虑的假设**: A1-RC-03, A4-RC-04
**排除的假设**: A1-RC-03（存储硬件故障）：检查操作系统dmesg日志和磁盘SMART信息，未发现硬件错误。, A4-RC-04（CN配置错误）：问题表现为DN进程异常和CM通信故障，CN节点本身进程正常，排除CN配置问题。

### 根因确认 [T+25m]

DBA 详细审查 DN1 节点数据库日志中 cm_ctl 操作时间点附近的记录，并与操作记录核对。发现执行切换操作的运维人员其终端环境变量 PATH 指向了另一套 GaussDB 6.0 安装目录下的 bin 路径。

**确认根因**: E3-RC-04
**证据**: 1. DN1 的 postgresql 日志显示，在故障时间点，接收到一个 'SWITCHOVER' 指令后，CM Agent 日志立即报错 'Unsupported protocol version'，随后进程终止。
2. 在运维人员的操作终端执行 `which cm_ctl` 和 `/opt/gaussdb_6.0/app/bin/cm_ctl --version`，确认其使用了 6.0 版本的 cm_ctl 工具。
3. 在集群正常节点上，使用 `cm_ctl --version` 确认集群实际 CM 版本为 5.0.0。
4. 模拟测试：在测试环境使用 6.0 的 cm_ctl 连接 5.0.0 的 CM Agent，复现了 'Unsupported protocol version' 错误和 Agent 退出的现象。

### 修复措施

修复版本不兼容导致的问题，并恢复集群服务。

**修复操作**:

- 1. 在运维堡垒机上统一规范环境变量，确保 PATH 优先指向与目标集群版本一致的运维工具路径。
- 2. 手动启动故障的 DN1 节点进程：`gs_ctl start -D /opt/gaussdb/data/dn1 -Z single_node`。
- 3. 待 DN1 启动后，使用与集群版本一致的 cm_ctl 工具（5.0.0）将其重新加入集群并设置为备机：`cm_ctl set --param --agent --server -k role -v standby`。
- 4. 通过 cm_ctl 查询确认所有节点状态恢复为 Normal。
- 5. 制定运维操作规范，强制要求在操作前使用 `cm_ctl --version` 校验工具与集群版本一致性。
