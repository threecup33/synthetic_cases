# 分布式GaussDB集群因业务高峰内存突增触发OOM，导致DN进程被杀集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `16GB`
  - `work_mem` = `256MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-01** → **OB-019**: 业务高峰期并发执行多个包含大表Hash Join的复杂查询，每个查询的work_mem配置较高，导致DN进程总内存需求（shared_buffers + work_mem * 并发数 + 其他开销）瞬间超过物理内存上限，触发操作系统OOM Killer。
- **OB-019** → **OB-056**: OOM Killer根据评分机制，选择内存占用最高的GaussDB DN主进程（gaussdb）进行强制终止（kill -9），导致该DN进程异常退出。
- **OB-056** → **OB-041**: 在分布式集群（一主两备）中，一个DN主进程异常退出后，CM（Cluster Manager）尝试触发备DN自动接管。但由于内存突增是瞬间并发压力导致，备DN在启动并尝试回放WAL日志、重建共享缓冲区时，可能面临类似的内存压力或短暂延迟，导致CM在设定的故障切换时间内未能成功恢复该DN实例，使得该数据分片（Shard）不可用。当多数派（超过一半）的DN分片因类似原因或连锁反应进入不可用状态时，整个集群因无法满足多数派写入或数据一致性要求，进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过gs_ctl query查询集群状态，发现集群状态为不可用（Unavailable），业务应用反馈所有连接请求均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl工具检查集群整体状态。发现其中一个数据节点（DN1）状态为Down，其备节点状态为Promoting但未成功。登录DN1所在服务器，检查GaussDB日志（pg_log/）。

**观察到的现象**: OB-056, OB-019

**执行的命令**:

```sql
cm_ctl query -Cvid all
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
dmesg | tail -20
```

**关键发现**: 1. cm_ctl显示DN1状态为Down。2. GaussDB日志在故障时间点附近有进程意外终止的记录。3. 操作系统dmesg日志中明确记录“Out of memory: Killed process (gaussdb)”。

**考虑的假设**: A1-RC-03, A1-RC-04, A1-RC-01
**排除的假设**: A1-RC-03：检查存储SMART信息及磁盘坏块，未发现异常。, A1-RC-04：尝试以单机模式启动该DN（gs_ctl start -D /gaussdb/data/dn1 -M standby），启动成功且未报数据文件错误，初步排除数据文件损坏。

### 根因确认 [T+25m]

进一步分析故障时间点前后的数据库负载和内存使用情况。查询dbe_perf.session_history和dbe_perf.statement_history，定位故障时刻正在执行的SQL。同时，检查操作系统监控历史数据。

**确认根因**: A1-RC-01
**证据**: 1. 语句历史显示，在故障发生前瞬间，有多个并发会话同时执行涉及大表（千万级）关联查询的报表任务，执行计划显示使用了Hash Join。2. 操作系统监控历史显示，在故障时刻，DN1服务器的内存使用率在几秒内从70%飙升至99%，随后触发OOM Killer。3. 根据work_mem配置（256MB）和当时的并发连接数（约30个活跃会话执行复杂查询），估算的峰值工作内存需求可能超过7GB，叠加shared_buffers等固定开销，超出了max_process_memory和物理内存的承受范围。

### 修复措施

1. 紧急措施：通过cm_ctl手动启动DN1（cm_ctl start -n dn1）。由于业务高峰已过，内存压力减小，启动成功。集群状态恢复为Available。2. 长期优化：a) 优化问题SQL，增加索引避免全表扫描和超大Hash Join。b) 调整work_mem参数，针对报表库和OLTP库设置不同的会话级别参数。c) 考虑引入查询队列（resource pool）或并发控制，避免多个内存密集型查询同时执行。d) 扩容DN服务器物理内存。

**修复操作**:

- cm_ctl start -n dn1
- 调整work_mem参数
- 为相关报表SQL创建索引
- 优化业务调度，错峰执行内存密集型任务
