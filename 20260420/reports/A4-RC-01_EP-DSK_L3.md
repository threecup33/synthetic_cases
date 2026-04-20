# 分布式GaussDB集群因CN进程OOM崩溃引发服务不可用及磁盘告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `256MB`
  - `thread_pool_workers` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或并发大查询消耗内存超出节点物理内存上限，触发Linux内核OOM Killer机制，强制终止进程以释放内存。
- **OB-019** → **OB-056**: OOM Killer选择并杀死了CN进程（在分布式架构中，CN进程在操作系统层面表现为一个数据库进程），导致CN进程异常退出。
- **OB-056** → **OB-041**: 在分布式集群中，CN是协调节点，负责接收客户端请求和分发查询。主CN进程崩溃后，集群无法处理新的SQL请求，导致整个集群对外服务不可用。
- **OB-041** → **OB-042**: 集群进入不可用状态后，CM（Cluster Manager）可能将CN标记为故障，或CN进程本身已不存在，导致所有新的客户端连接请求（如通过gsql）都被拒绝。
- **OB-042** → **OB-024**: 由于客户端连接被拒绝，应用和监控系统无法连接到数据库执行常规的日志轮转、临时文件清理等维护任务。同时，数据库内部可能因进程异常退出留下未清理的临时文件或core dump文件，这些文件持续占用磁盘空间，最终触发磁盘使用率告警。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-041, OB-042
- 排除证据: 通过 `df -h` 检查CN节点磁盘，发现 `/data` 目录使用率为95%，但 `/data/gaussdb/pg_xlog` (WAL目录) 大小正常。进一步检查 `pg_log` 发现无 'could not write to log file' 或 'disk full' 等WAL写入错误日志。使用 `gsql -d postgres -p 25308 -c 'SELECT * FROM pg_stat_get_wal_senders();'` 在主DN上查询WAL发送状态也正常。磁盘空间主要被 `/data/core` 目录下新生成的大型core dump文件和 `/data/gaussdb/pg_log` 下堆积的日志文件占用，而非WAL文件。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB集群中协调节点（CN）所在服务器的 `/data` 分区磁盘使用率超过90%阈值。同时，业务侧反馈应用无法连接到数据库。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA首先登录告警的CN节点服务器，检查磁盘空间详情，并尝试连接数据库查看状态。

**观察到的现象**: OB-041, OB-042

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/gaussdb/*
```

```sql
gsql -d postgres -h 192.168.1.10 -p 25308 -U dbadmin -c 'SELECT 1;'
```

```sql
cm_ctl query -Cvid
```

**关键发现**: `df -h` 确认 `/data` 使用率95%。`du` 发现 `/data/core` 下有一个约4GB的core文件（时间戳约在告警前30分钟），且 `/data/gaussdb/pg_log` 目录较大。`gsql` 连接失败，报错 'Connection refused'。`cm_ctl` 显示集群状态为 'Unavailable'，CN节点状态为 'Down'。

**考虑的假设**: A4-RC-02, A4-RC-01
**排除的假设**: A4-RC-02：检查WAL目录大小正常，且日志中无WAL写入失败记录，排除了因磁盘满导致WAL写入失败进而使CN崩溃的假设。

### 根因确认 [T+25m]

排除磁盘满导致WAL写入失败的假设后，重点排查CN进程异常退出的原因。检查系统日志和数据库日志。

**确认根因**: A4-RC-01
**证据**: 1. 检查 `/var/log/messages`，发现关键日志行：`kernel: gaussdb invoked oom-killer: gfp_mask=...` 和 `kernel: Killed process (gaussdb) pid 12345, UID 1000, total-vm:...`，时间点与core文件生成时间吻合。2. 检查 `/data/gaussdb/pg_log/postgresql-2024-*.log`，在OOM时间点前，发现大量复杂查询正在执行，且 `dbe_perf.session_memory` 视图的历史快照显示某些会话的内存使用异常高。3. Core文件分析（使用gdb）指向内存分配失败时的堆栈，与一个处理超大结果集的聚合函数相关。结合 `max_process_memory` 配置和当时并发查询数量，推断并发内存需求超出物理内存，触发OOM。

### 修复措施

清理磁盘空间，重启CN进程，并优化配置防止OOM再次发生。

**修复操作**:

- 1. 清理 `/data/core` 下的历史core dump文件及 `/data/gaussdb/pg_log` 下的旧日志文件以释放磁盘空间。
- 2. 使用 `cm_ctl start -n cn1` 命令重启CN节点进程。
- 3. 优化应用SQL，为涉及大表聚合的查询增加 `LIMIT` 或优化条件。
- 4. 临时调低 `work_mem` 参数，并设置 `max_process_memory` 为更保守的值（如物理内存的70%）。
- 5. 部署更细粒度的会话内存监控告警。
