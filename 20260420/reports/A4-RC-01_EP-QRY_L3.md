# 分布式集群CN节点OOM导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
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
  - `work_mem` = `64MB`
  - `max_process_memory` = `32GB`
  - `thread_pool_workers` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或work_mem配置不当，内存使用量持续增长，最终超过操作系统限制，被OOM Killer强制终止。
- **OB-019** → **OB-056**: OOM Killer强制终止CN进程，导致该CN节点上的数据库服务进程异常退出，表现为单节点进程退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现CN进程异常退出，节点无法响应，因此判定该CN节点下线。
- **OB-040** → **OB-043**: 在分布式架构中，一个CN节点下线后，集群无法提供完整的服务能力（例如部分数据分片的查询路由失效），集群状态自动切换为降级运行。
- **OB-043** → **OB-004**: 集群降级后，剩余存活的CN节点需要处理原属于故障CN节点的查询请求，负载激增，同时部分跨节点查询可能因路由失败而重试或等待，导致整体查询响应时间显著升高。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA通过 `df -h` 命令检查CN节点磁盘使用率，发现数据盘和WAL盘使用率均未超过80%。同时，检查 `pg_log` 目录下的数据库日志，未发现因磁盘满导致的 'could not write to WAL segment' 或 'No space left on device' 错误。因此排除磁盘满导致CN故障的假设。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统告警，多个核心应用的数据库查询响应时间（P99）从正常的100ms内飙升至5秒以上，大量应用连接超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录集群管理节点，使用 `cm_ctl query -Cvid` 查看集群状态。发现集群状态为 `Degraded`，且有一个CN节点（cn3）状态为 `Down`。同时，通过 `gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_threadpool_status;"` 发现存活CN节点的活跃线程数接近配置上限，队列中有积压。初步怀疑是CN节点故障导致负载转移。

**观察到的现象**: OB-043, OB-040, OB-015

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

**关键发现**: 集群状态为降级（Degraded），节点cn3状态为Down。存活CN节点线程池繁忙。

**考虑的假设**: A4-RC-02, A4-RC-03
**排除的假设**: A4-RC-02 (通过磁盘检查排除), A4-RC-03 (通过 `ping` 和 `ss` 命令检查网络连通性和端口状态，排除网络中断)

### 根因确认 [T+20m]

DBA登录故障CN节点（cn3），首先检查磁盘空间（排除A4-RC-02）。然后检查操作系统日志 `/var/log/messages`，发现关键条目：`kernel: gaussdb invoked oom-killer: gfp_mask=...` 和 `kernel: Killed process (gaussdb) ...`。这表明CN进程因内存不足被系统杀死。进一步检查数据库日志 `~/gaussdb/log/pg_log/postgresql-*.log`，发现在进程退出前，有大量复杂查询执行，且通过 `dbe_perf.session_memory` 视图（在故障前快照中）可观察到会话内存使用量异常高。结合 `work_mem=64MB` 的配置和当时高并发复杂查询（涉及大表Hash Join）的场景，推断是并发查询消耗的 `work_mem` 总量超出了 `max_process_memory` 限制，导致进程内存耗尽触发OOM。

**确认根因**: A4-RC-01
**证据**: 1. 操作系统日志 `/var/log/messages` 明确记录gaussdb进程被OOM Killer杀死。2. 数据库日志显示进程退出前正在处理大量消耗内存的查询。3. 故障前监控显示该CN节点内存使用率持续攀升至接近100%。

### 修复措施

1. 短期恢复：通过 `cm_ctl start -n cn3` 命令重启故障CN节点，使其重新加入集群，恢复完整服务能力。2. 长期优化：a) 调整 `work_mem` 参数至更合理的水平（如16MB），并设置 `statement_mem` 对单条语句进行限制。b) 优化问题查询，对参与Hash Join的大表增加合适的索引，避免全表扫描和内存哈希。c) 加强监控，对CN节点的内存使用率设置告警阈值。

**修复操作**:

- 检查并清理操作系统日志确认OOM
- 使用cm_ctl重启cn3节点
- 调整数据库内存相关参数
- 优化高内存消耗的SQL语句
