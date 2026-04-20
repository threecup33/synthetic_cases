# 分布式GaussDB集群CN节点OOM引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `256MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或突发高负载导致内存使用量持续增长，最终超过操作系统物理内存限制，触发Linux OOM Killer机制强制终止进程。
- **C2-RC-02** → **OB-019**: CN节点上work_mem参数配置过大，多个并发复杂查询（如排序、哈希连接）同时执行，各自申请大量work_mem内存，导致系统总内存需求远超物理内存上限，触发OOM Killer。
- **OB-019** → **OB-056**: OOM Killer强制终止了CN进程（在分布式架构中，CN进程在CM视角下类似于一个特殊的DN），导致该节点上的数据库服务进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现CN节点进程消失，无法响应心跳请求，连续超时后，CM判定该节点下线。
- **OB-040** → **OB-043**: 在分布式集群中，CN节点负责协调和路由。一个CN节点下线后，集群虽然仍能运行，但部分业务连接和查询路由会受到影响，集群进入降级运行状态，整体服务能力下降。
- **OB-043** → **OB-005**: 集群降级后，剩余CN节点负载激增，处理能力不足，导致大量查询在队列中等待或执行缓慢，表现为语句长时间running无进展。
- **OB-005** → **OB-025**: 长时间运行的查询（特别是UPDATE/DELETE大事务）会持续产生大量WAL日志。由于查询未完成，其关联的WAL日志无法被回收或归档，导致pg_xlog（或pg_wal）目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接占用了大量磁盘空间，导致数据库所在分区的磁盘使用率快速上升并超过告警阈值。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 使用 `df -h` 和 `du -sh $GAUSSHOME/pg_xlog` 命令检查，发现WAL目录所在分区使用率虽高（95%），但仍有少量剩余空间（>1%）。同时，检查CN节点日志（`tail -f $GAUSSHOME/pg_log/postgresql-*.log`）未发现“could not write to log file”或“disk full”等WAL写入失败的错误。磁盘满通常是WAL增长的结果而非原因，且不会直接导致进程消失。

### 假设 2: A4-RC-03 — CN与DN连接中断

- 支持该假设的 OB: OB-043, OB-005
- 排除证据: 通过 `cm_ctl query` 检查集群状态，发现所有DN节点状态均为“Normal”。在幸存的另一个CN节点上使用 `gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"` 查看线程池连接，未发现大量与DN连接失败的异常。同时，检查故障CN节点宕机前的日志（`grep -E 'FATAL|ERROR' $GAUSSHOME/pg_log/最新日志文件 | grep -i connect`），未发现与DN连接中断相关的致命错误。连接中断通常不会导致CN进程自身退出。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘使用率告警，显示生产集群中一个CN节点（cn1）的数据库数据目录所在磁盘分区使用率达到95%，超过90%的阈值。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA首先登录告警的cn1节点，检查磁盘空间构成。同时，通过集群管理工具查看整体状态。

**观察到的现象**: OB-025, OB-040, OB-043

**执行的命令**:

```sql
ssh cn1
```

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/base/* | sort -rh | head -10
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. `/data/gaussdb` 分区使用率95%。2. `du` 命令显示 `pg_xlog` 目录异常巨大，占用了约70%的空间。3. `cm_ctl query` 显示 cn1 节点状态为“Down”，集群状态为“Degraded”。业务查询被路由到剩余的cn2节点，导致cn2负载很高。

**考虑的假设**: A4-RC-02, A4-RC-03
**排除的假设**: A4-RC-02 (通过检查日志无WAL写入失败错误和剩余空间>1%排除), A4-RC-03 (通过检查集群状态和日志无连接中断致命错误排除)

### 排查过程 [T+20m]

聚焦于cn1节点为何下线。检查该节点的操作系统日志和数据库日志。

**观察到的现象**: OB-019, OB-056, OB-005

**执行的命令**:

```sql
ssh cn1
```

```sql
sudo journalctl -k --since "2 hours ago" | grep -i oom
```

```sql
tail -n 100 $GAUSSHOME/pg_log/postgresql-*.log
```

```sql
gsql -d postgres -h cn2 -c "SELECT datname, usename, state, query FROM dbe_perf.session_history WHERE node_name = 'cn1' AND state = 'active' ORDER BY query_start DESC LIMIT 10;"
```

**关键发现**: 1. 操作系统日志 (`journalctl`) 中明确记录：`"Out of memory: Killed process XXXX (gaussdb)"`。2. 数据库日志在OOM时间点附近无其他异常错误，进程是突然终止的。3. 从历史会话查询发现，在cn1宕机前，有多个并发执行的大型报表查询，涉及多表关联和排序。

**考虑的假设**: A4-RC-01, C2-RC-02

### 根因确认 [T+35m]

结合OOM日志和当时的查询特征，深入分析内存配置。

**执行的命令**:

```sql
ssh cn1
```

```sql
cat $GAUSSHOME/data/postgresql.conf | grep -E "work_mem|max_connections"
```

```sql
free -h
```

```sql
gsql -d postgres -h cn2 -c "SELECT name, setting FROM pg_settings WHERE name IN ('work_mem', 'max_process_memory');"
```

**确认根因**: A4-RC-01, C2-RC-02
**证据**: 1. 确认 `work_mem` 参数在 cn1 上设置为 256MB。2. 根据历史会话，当时约有15个复杂查询并发执行。3. 理论峰值内存消耗：每个查询可能使用多个 work_mem 工作区（用于排序、哈希等），假设每个查询平均使用2个，则总消耗可达 15 * 2 * 256MB = 7.68GB。这还不包括 shared_buffers、会话私有内存等。而该CN节点的物理内存为32GB，但 `max_process_memory` 限制了单个CN进程的总内存使用，并发高峰时触发了OOM。根本原因是 `work_mem` 配置对于高并发复杂查询场景过大（C2-RC-02），叠加可能存在的内存管理或泄漏问题（A4-RC-01），共同导致CN进程内存耗尽被系统杀死。

### 修复措施

采取临时和长期措施恢复服务并防止复发。

**修复操作**:

- 1. 临时扩容cn1节点磁盘空间，清理部分历史日志。
- 2. 使用 `cm_ctl start -n cn1` 重启下线的CN节点。
- 3. 在业务低峰期，动态调整 `work_mem` 参数至更合理的值（如64MB）：`gsql -d postgres -c 'ALTER SYSTEM SET work_mem TO \"64MB\"; SELECT pg_reload_conf();'`。
- 4. 优化问题报表查询，增加索引避免全表排序，并考虑分批执行。
- 5. 加强监控，对CN节点的内存使用率和OOM事件设置告警。
