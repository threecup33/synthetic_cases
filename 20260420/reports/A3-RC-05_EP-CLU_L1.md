# 备DN健康检查失败导致主备切换卡住，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_auto_switchover` = `on`
  - `health_check_timeout` = `30s`
  - `failover_timeout` = `300s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A3-RC-05** → **OB-044**: 在主DN异常退出后，CM（Cluster Manager）启动选主流程。但由于备DN的健康检查（如进程状态、数据目录、网络连通性）长期无法通过，CM无法将任何备DN提升为新的主DN，导致选主流程卡在等待健康节点就绪的阶段，无法完成。
- **OB-044** → **OB-041**: 选主流程无法完成，导致整个数据库集群在较长时间内（超过配置的故障切换超时时间）没有可用的主DN。由于没有主DN，所有读写请求都无法被处理，集群对外表现为完全不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为“不可用”。业务应用反馈所有数据库连接均失败，报错“无法连接到服务器”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查集群整体状态，发现集群处于无主状态。进一步检查CM日志和DN状态，发现主DN进程已退出，但备DN未能成功接管。

**观察到的现象**: OB-044, OB-041

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
cm_ctl query -v
```

```sql
tail -100 /gaussdb/app/log/cm/cm_agent-*.log
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

**关键发现**: `cm_ctl query -Cv` 显示集群状态为“Unavailable”。`cm_ctl query -v` 显示DN实例列表中，原主DN状态为“Down”，两个备DN状态均为“Unknown”。CM Agent日志显示，在主DN故障后，CM启动了选主流程，但反复尝试对备DN进行健康检查均失败，日志中有大量“Health check for standby DN failed”的记录。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-05
**排除的假设**: A3-RC-01 (网络抖动致选主超时)：检查网络监控和CM日志，未发现网络丢包或延迟突增的迹象，且选主流程已启动，并非因网络问题无法发起。, A3-RC-02 (备DN同步落后超阈值致接管被拒)：通过检查原主DN最后已知的LSN和备DN的replay LSN（虽然备DN进程未完全启动），差距在可接受范围内，且CM日志中未出现同步落后的告警，而是直接报告健康检查失败。

### 根因确认 [T+25m]

深入分析备DN健康检查失败的具体原因。登录到备DN节点，尝试手动启动备DN进程并观察日志。

**确认根因**: A3-RC-05
**证据**: 在备DN节点执行 `gs_ctl start -D /gaussdb/data/dn1 -M standby` 后，进程短暂启动后立刻退出。查看备DN的 `pg_log/postgresql-*.log`，发现错误日志：“FATAL: could not open directory "/gaussdb/data/dn1/pg_xlog": Permission denied”。检查目录权限，发现 `/gaussdb/data/dn1/pg_xlog` 目录的属主被误修改，不再是运行数据库的 `omm` 用户，导致备DN进程无法读取WAL目录，健康检查中的文件系统检查项失败。CM的周期性健康检查因此始终无法通过，选主流程被阻塞。

### 修复措施

修复备DN的数据目录权限，恢复集群可用性。

**修复操作**:

- 在备DN节点上，使用root用户执行 `chown -R omm:dbgrp /gaussdb/data/dn1/pg_xlog` 修复目录权限。
- 通过CM手动触发重新选举：`cm_ctl switchover -n <备DN节点ID>`。
- 观察CM日志和集群状态，确认新的主DN选举成功并上线。
- 验证业务连接和基本读写功能恢复正常。
- 制定巡检规范，将关键目录权限检查加入日常巡检项。
