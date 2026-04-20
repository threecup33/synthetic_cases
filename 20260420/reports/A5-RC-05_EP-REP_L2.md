# 容灾倒换因备集群内存不足失败导致复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-05_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-05 — 备集群资源不足无法启动 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `cstore_buffers` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-05 | RC | 备集群资源不足无法启动 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-05** → **OB-055**: 容灾倒换时，备集群的DN节点因内存资源不足，无法完成启动和恢复流程，导致备DN拒绝接管主角色。
- **OB-055** → **OB-045**: 由于备DN拒绝接管，集群管理器（CM）无法成功选出新的主DN，导致该分片（Shard）或整个集群（单分片场景）进入无主状态，无法提供读写服务。
- **OB-045** → **OB-034**: 集群进入无主状态后，主备复制链路中断，WAL发送进程停止工作。监控系统检测到主库的sent_lsn长时间不推进，而备库的replay_lsn停滞，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产集群（Cluster_A）的某个分片（DN_Group_1）主备复制延迟持续升高，且延迟值已超过30分钟。告警来源为对`pg_stat_replication`视图的监控。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录生产集群主CN，检查复制状态和集群状态。首先确认复制链路状态，发现WAL发送进程状态异常。接着检查集群管理器状态，发现DN组状态异常。

**观察到的现象**: OB-034, OB-045

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name LIKE '%DN_Group_1%';"
```

```sql
cm_ctl query -Cvid all
```

```sql
gsql -p 25308 -d postgres -c "SELECT node_name, node_type, instance_role, db_state, detail FROM pgxc_node;"
```

```sql
ssh standby_node "ps aux | grep gaussdb | grep -v grep"
```

**关键发现**: 1. `pg_stat_replication`中对应备DN的WAL发送进程状态为`startup`，但sent_lsn长时间未更新。2. `cm_ctl query`显示DN_Group_1的状态为`Unavailable`，角色为`Unknown`。3. `pgxc_node`视图显示该DN实例状态为`Down`。4. 登录到备集群的对应备DN节点，发现gaussdb进程不存在。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-05
**排除的假设**: A5-RC-01：检查网络连通性（ping, telnet）和防火墙规则，备集群网络正常，排除网络中断。, A5-RC-03：检查主集群WAL归档和备集群恢复点，日志显示在倒换前备集群已追齐LSN，排除数据未追齐。

### 根因确认 [T+25m]

尝试手动在备集群启动故障的备DN，以获取更详细的错误信息。启动命令失败，查看数据库启动日志。

**确认根因**: A5-RC-05
**证据**: 执行 `gs_ctl start -D /gaussdb/data/dn1 -Z datanode` 启动备DN失败。查看 `/gaussdb/data/dn1/pg_log/postgresql-*.log`，发现关键错误日志：`FATAL:  could not map anonymous shared memory: Cannot allocate memory` 和 `HINT:  This error usually means that GaussDB's request for a shared memory segment exceeded available memory or swap space, or exceeded kernel SHMALL parameter.`。进一步检查备集群节点内存使用，发现 `free -m` 显示可用内存极少，且多个其他非数据库进程占用了大量内存，导致数据库启动时无法分配足够的共享内存（shared_buffers + cstore_buffers等）。

### 修复措施

清理备集群节点上的非必要进程以释放内存，然后重新启动备DN，并优化备集群节点的资源保障策略。

**修复操作**:

- 在备集群节点上，停止非关键的应用程序和服务，释放内存资源。
- 再次执行 `gs_ctl start -D /gaussdb/data/dn1 -Z datanode`，启动成功。
- 观察CM自动完成选主，DN_Group_1状态恢复为`Normal`，复制延迟逐渐消除。
- 制定并实施备集群资源隔离策略，确保为GaussDB预留足够的内存资源，防止被其他应用挤占。
