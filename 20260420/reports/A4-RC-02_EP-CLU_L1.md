# CN节点磁盘满导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_log_directory` = `/gaussdb/data/dn1/pg_xlog`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点数据盘（包含WAL目录）被大量临时文件或日志占满，导致磁盘使用率达到100%，无法写入新数据。
- **OB-024** → **OB-041**: CN节点磁盘满导致其无法写入WAL日志，数据库进程因I/O错误而异常退出。CM（Cluster Manager）检测到CN节点下线，由于集群配置为所有CN必须在线（或主CN故障），集群状态变为不可用，拒绝所有客户端连接。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，显示集群状态为“不可用”。业务应用反馈所有数据库连接均失败，错误信息提示“无法连接到服务器”。通过gsql尝试连接任意CN节点均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先通过集群管理工具检查集群整体状态。发现主CN节点状态异常。

**观察到的现象**: OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl status -D /gaussdb/data/dn1
```

**关键发现**: cm_ctl查询显示集群状态为“Unavailable”。进一步检查发现，主CN（Coordinator Node）的数据库进程已不存在。尝试在CN节点上启动数据库进程失败，日志中提示“Could not write to file "/gaussdb/data/dn1/pg_xlog/...": No space left on device”。

**考虑的假设**: A4-RC-01, A4-RC-02, A4-RC-03
**排除的假设**: A4-RC-01: 检查系统日志/var/log/messages，未发现OOM Killer记录。, A4-RC-03: 检查CN节点网络配置和到DN的心跳，网络连通性正常，排除网络中断。

### 根因确认 [T+10m]

聚焦于CN节点启动失败的日志错误“No space left on device”。登录故障CN节点检查磁盘空间。

**确认根因**: A4-RC-02
**证据**: 执行`df -h`发现CN节点的数据盘挂载点`/gaussdb`使用率为100%。进一步使用`du -sh /gaussdb/data/dn1/*`排查，发现`pg_xlog`（WAL日志）目录大小正常，但`pg_log`（运行日志）目录异常巨大，超过200GB。检查发现由于日志轮转配置错误，导致数据库运行日志无限增长，最终占满整个磁盘。磁盘满导致CN进程无法写入新的WAL日志，进程崩溃退出。

### 修复措施

清理磁盘空间并修正配置，恢复集群。

**修复操作**:

- 1. 临时清理：在CN节点上，归档并删除过期的历史日志文件 `rm -f /gaussdb/data/dn1/pg_log/postgresql-2024*.log`。
- 2. 启动CN：使用 `gs_ctl start -D /gaussdb/data/dn1 -M primary` 启动CN数据库进程。
- 3. 验证集群：使用 `cm_ctl query -Cvid` 确认集群状态恢复为“Normal”。
- 4. 永久修复：修改CN节点的 `postgresql.conf`，正确设置 `log_rotation_age` 和 `log_rotation_size`，并配置日志清理策略。
