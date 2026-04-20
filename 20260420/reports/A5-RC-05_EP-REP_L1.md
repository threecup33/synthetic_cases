# 容灾倒换因备集群内存不足失败导致主备复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-05_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-05 — 备集群资源不足无法启动 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-05 | RC | 备集群资源不足无法启动 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-05** → **OB-055**: 容灾倒换时，备集群所在节点的物理内存资源严重不足，导致备DN进程在尝试启动并接管服务时，因无法分配足够的共享内存和会话内存而启动失败，CM（Cluster Manager）检测到备DN启动失败，判定其无法接管，因此拒绝其提升为主。
- **OB-055** → **OB-034**: 备DN拒绝接管后，主备复制链路无法建立或重建。主库产生的WAL日志无法发送到备库，或者备库的WAL接收进程（walreceiver）无法正常工作，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续增长且无法恢复。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产主库与容灾备库之间的复制延迟持续升高，已超过30分钟，且延迟值（replay_lag）仍在不断增长。告警来源为复制延迟监控脚本。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，检查复制状态。发现WAL sender进程状态异常，备库连接断开。尝试手动触发容灾切换测试，发现切换失败。

**观察到的现象**: OB-035, OB-055

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
cm_ctl switchover -n standby_node_name
```

**关键发现**: pg_stat_replication视图为空，无活跃的WAL sender进程。执行cm_ctl switchover命令后，返回错误信息："Failed to promote standby node, check standby log for details."

**考虑的假设**: A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-01 (容灾网络中断致数据未同步)：检查主备节点间网络连通性（ping, telnet 端口）正常，排除网络问题。, A5-RC-03 (备集群数据未追齐主集群)：登录备库原节点（此时未运行数据库），检查pg_wal目录，发现WAL日志完整，且通过gs_ctl build重建备库的测试也失败，排除数据不一致问题。

### 根因确认 [T+30m]

登录备库所在服务器，检查系统资源和数据库日志，定位启动失败的根本原因。

**确认根因**: A5-RC-05
**证据**: 1. 检查备库服务器内存使用：`free -g` 显示可用内存仅剩不到1GB。2. 检查备库启动日志（pg_log/）：发现大量类似 `"FATAL:  could not map anonymous shared memory: Cannot allocate memory"` 和 `"PANIC:  could not create shared memory segment: No space left on device"` 的错误。3. 调查发现，在计划容灾切换的时间点前后，备库服务器上有一个非数据库的批处理作业异常启动，占用了大量内存，导致系统剩余内存无法满足GaussDB实例启动时对shared_buffers(32GB)等内存区域的分配需求。

### 修复措施

释放备集群资源，确保备库可正常启动，恢复主备复制。

**修复操作**:

- 终止备库服务器上占用大量内存的异常批处理作业。
- 在备库服务器上执行 `sysctl -w vm.drop_caches=3` 释放部分系统缓存（非生产环境谨慎操作）。
- 使用 `cm_ctl start -n standby_node_name` 命令重新启动备库节点。
- 备库启动成功后，主备复制链路自动恢复，监控显示复制延迟逐渐降为0。
- 制定策略，确保容灾备集群服务器资源专用于数据库，并加强资源监控告警。
