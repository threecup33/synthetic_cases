# 分布式GaussDB集群因DN内存超限被OOM Killer终止导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `work_mem` = `256MB`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-01** → **OB-019**: DN节点上运行的复杂分析查询消耗大量work_mem，并发执行导致总内存需求远超节点物理内存，触发操作系统OOM Killer。
- **OB-019** → **OB-056**: OOM Killer选择并强制终止了消耗内存最多的GaussDB DN主进程，导致该DN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现该DN进程消失，节点状态变为不可达，CM将其标记为下线。
- **OB-040** → **OB-041**: 在分布式部署（一主两备）中，一个DN下线导致其所在分片（Shard）的多数派（2/3）失效，该分片无法提供读写服务，进而导致整个集群进入不可用状态。
- **OB-041** → **OB-004**: 集群不可用导致所有发往故障分片的查询（包括跨分片查询）被阻塞或失败，应用端感知为查询超时和响应时间急剧升高。

## 误导假设

### 假设 1: A1-RC-02 — 网络分区致多数派DN失联

- 支持该假设的 OB: OB-040, OB-041
- 排除证据: 使用 `cm_ctl query -Cvid` 检查集群状态，发现故障DN节点的网络IP在CM和其他节点上仍可ping通。检查 `/var/log/messages` 和 GaussDB 的 `pg_log`，未发现网络接口错误或大量TCP重传记录。同时，故障DN节点上的其他进程（如SSH）通信正常，排除了网络分区导致失联的可能性。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，核心报表查询接口平均响应时间从正常的2秒内飙升至30秒以上，大量请求超时。DBA收到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN，检查当前活动会话和集群状态。发现大量查询状态为‘active’但长时间无进展。尝试执行`cm_ctl query`查看集群整体状态时，命令返回缓慢且提示部分分片不可用。

**观察到的现象**: OB-005, OB-040, OB-041

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, state FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: `pgxc_node`视图显示其中一个DN（dn1）状态为‘unknown’。`cm_ctl query`输出显示集群状态为‘Unavailable’，具体原因为分片1（包含dn1, dn2, dn3）的多数派不可用，dn1被标记为‘Down’。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-02 (通过检查网络连通性和系统日志排除)

### 根因确认 [T+25m]

登录故障DN1所在物理服务器进行调查。首先检查GaussDB进程是否存在，发现不存在。检查操作系统日志寻找线索。

**执行的命令**:

```sql
ssh dn1_host "ps aux | grep gaussdb"
```

```sql
ssh dn1_host "sudo tail -100 /var/log/messages"
```

**确认根因**: A1-RC-01
**证据**: 在`/var/log/messages`中发现了关键日志：`Out of memory: Killed process 12345 (gaussdb) total-vm:67012344kB, anon-rss:33015000kB, file-rss:0kB, shmem-rss:0kB`。这表明GaussDB DN进程因占用过多RSS内存而被OOM Killer强制终止。进一步检查该节点在故障前的`dbe_perf.session_memory`视图记录（从历史监控中获取），显示在OOM发生前，有多个会话执行带有大规模HASH JOIN和排序的报表查询，每个会话的`work_mem`使用都接近配置的256MB，总内存消耗远超`max_process_memory`限制。

### 修复措施

1. 通过CM重启故障DN1：`cm_ctl start -n dn1`。DN1从备DN同步数据后恢复在线，集群状态恢复正常。
2. 为避免再次发生，采取临时措施：在业务低峰期，通过`ALTER SYSTEM SET work_mem TO '128MB'` 临时降低全局work_mem设置，限制单查询内存消耗。
3. 长期优化：与开发团队review问题查询语句，优化其执行计划，考虑增加索引避免大规模HASH JOIN；评估并调整`max_process_memory`与`work_mem`的配置比例，并设置会话级`work_mem`覆盖。

**修复操作**:

- 重启故障DN进程
- 临时调低work_mem参数
- 优化问题SQL及调整内存参数配置
