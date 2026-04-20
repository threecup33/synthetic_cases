# 分布式集群CN节点OOM崩溃叠加连接风暴导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `5000`
  - `thread_pool_attr` = `'16,2,0'`
  - `memory_limit` = `80%`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或并发查询消耗内存超出节点物理内存上限，触发操作系统OOM Killer机制，强制终止进程。
- **OB-019** → **OB-056**: OOM Killer强制终止了CN进程，导致CN节点上的数据库服务进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现CN进程消失，判定该CN节点下线。
- **OB-040** → **OB-043**: 在分布式集群中，一个CN节点下线后，集群仍可运行但处理能力下降，进入降级运行状态，负载会转移到剩余CN节点。
- **B1-RC-10** → **OB-018**: 应用端连接池配置过大，瞬间建立大量数据库连接并提交查询，导致pg_stat_activity中显示大量活跃查询。
- **OB-018** → **OB-014**: 活跃查询数量超过了CN节点线程池的处理能力，新的查询请求无法立即获得工作线程，开始在队列中积压等待。
- **OB-014** → **OB-004**: 查询在队列中等待时间变长，加上处理线程繁忙，导致从客户端视角观察到的端到端查询响应时间异常升高。
- **OB-043** → **OB-004**: 集群降级后，剩余存活的CN节点需要处理原属于故障节点的查询流量，负载激增，单个查询获取资源和执行的时间变长，整体响应时间升高。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 通过 `df -h` 检查CN节点数据目录和WAL目录所在磁盘，使用率均低于70%。通过 `gsql -d postgres -c 'SELECT * FROM pg_stat_archiver;'` 检查，发现last_failed_wal和last_failed_time均为空，近期归档成功，WAL写入正常，排除了磁盘满导致WAL写入失败的可能。

### 假设 2: A4-RC-03 — CN与DN连接中断

- 支持该假设的 OB: OB-039, OB-004
- 排除证据: 在存活的另一个CN节点上，使用 `gsql -d postgres -c 'SELECT * FROM dbe_perf.global_threadpool_status;'` 查看线程池状态，发现工作线程繁忙但连接池状态正常。进一步通过 `gsql -d postgres -c 'SELECT * FROM pgxc_node;'` 确认所有DN节点状态均为 'Normal'，且在该CN节点上执行简单查询 `SELECT 1 FROM dn_instance;` 可以成功返回结果，证明CN与DN的网络连接是通的。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发大量应用超时告警，业务方投诉核心交易接口响应时间从平均50ms飙升到5秒以上，成功率下降。DBA登录监控系统，发现集群平均查询响应时间（P99）指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录集群管理节点，使用 `cm_ctl query -Cvid` 查看集群状态，发现一个CN节点状态显示为“Down”。同时，在存活的CN节点上，使用 `gsql -d postgres -c 'SELECT count(*), state FROM pg_stat_activity GROUP BY state;'` 发现大量'active'状态的会话。
考虑到一个CN节点宕机，首先怀疑是磁盘或网络问题。

**观察到的现象**: OB-040, OB-043, OB-018

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

**关键发现**: 集群中一个CN节点状态为Down。存活CN节点上有超过300个活跃会话。

**考虑的假设**: A4-RC-02, A4-RC-03
**排除的假设**: A4-RC-02 (磁盘检查正常), A4-RC-03 (网络连通性正常)

### 根因确认 [T+25m]

排除磁盘和网络问题后，DBA登录故障CN节点所在物理机。首先检查操作系统日志 `/var/log/messages`，发现关键信息：`'kernel: gaussdb invoked oom-killer: gfp_mask=..., order=0, oom_score_adj=0'` 以及 `'kernel: Killed process pid (gaussdb)'`。确认OOM Killer触发了。
同时，检查应用日志，发现故障前有批量任务启动，连接池配置为500，瞬间向数据库建立了大量连接。在存活CN节点上查询 `dbe_perf.threadpool_status` 显示队列深度激增。

**确认根因**: A4-RC-01, B1-RC-10
**证据**: 1. 操作系统日志明确记录OOM Killer杀死了gaussdb进程，根因是CN进程内存耗尽。2. 应用日志和数据库活跃会话数证实故障前存在连接数激增，与线程池队列积压现象吻合。两个根因共同作用：连接风暴导致负载和内存需求激增，最终触发OOM使CN崩溃；CN崩溃后集群降级，剩余节点过载，导致查询响应时间持续高位。

### 修复措施

1. 紧急措施：在存活的CN节点上，通过 `gsql -d postgres -c 'SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = \'BatchApp\' AND state = \'idle\';'` 终止部分空闲的批量任务连接，缓解线程池压力。
2. 重启故障CN节点：使用 `cm_ctl start -n <node_name>` 重启下线的CN节点。
3. 长期优化：与开发团队协商，调整批量任务连接池大小，实施分批次提交。评估并调整CN节点的 `memory_limit` 和 `thread_pool_attr` 配置，并设置连接数限制。

**修复操作**:

- 终止部分空闲批量连接
- 重启故障CN节点服务
- 优化应用连接池配置和数据库内存参数
