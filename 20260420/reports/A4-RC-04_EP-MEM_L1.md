# CN节点因max_process_memory配置过低触发OOM导致服务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `8GB`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-04** → **OB-022**: CN节点上，`max_process_memory`参数被误配置为远小于物理内存，导致数据库进程可用的动态内存（如work_mem、maintenance_work_mem）上限过低。当并发执行需要大量内存的查询（如大表Hash Join、排序）时，进程会频繁尝试申请超出此限制的内存，触发内存上下文频繁的分配和释放，但部分内存因内部碎片或内存上下文管理开销，未能被及时、彻底地归还给操作系统，表现为进程的‘other’内存（非shared_buffers部分）使用率持续攀升。
- **OB-022** → **OB-019**: CN进程的‘other’内存使用率持续增长，逐渐耗尽操作系统分配给该进程的物理内存配额。由于`max_process_memory`限制的是数据库内部的内存上下文管理，而操作系统层面感知到的是进程的RSS（常驻内存集）持续增长。当RSS增长到接近或超过系统物理内存时，操作系统开始使用Swap。最终，当系统物理内存和Swap均被严重消耗，为保障系统核心功能，Linux内核的OOM Killer被触发，选择并杀死了内存占用最高的CN数据库进程。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示业务应用大量连接失败。登录其中一个Coordinator Node (CN) 所在服务器，发现系统日志（/var/log/messages）中存在内核OOM Killer记录，显示gaussdb进程因占用过多内存被强制终止。同时，操作系统监控显示该服务器在告警前内存使用率接近100%，Swap使用率激增。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

首先检查集群状态。使用cm_ctl查询集群状态，发现其中一个CN节点状态为‘Down’，其他CN和DN节点正常。尝试通过gsql连接故障CN失败。登录故障CN服务器，确认gaussdb进程已不存在。检查GaussDB日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log），发现进程在崩溃前无明显的错误或致命日志，属于异常退出。

**观察到的现象**: OB-019, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "select 1;"
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log
```

**关键发现**: 集群中一个CN节点进程消失，日志无异常。系统日志确认OOM Killer行为。

**考虑的假设**: A4-RC-01, A4-RC-04, C2-RC-02
**排除的假设**: A4-RC-01 (CN进程OOM崩溃)：OOM Killer是外部机制杀死进程，与数据库内部OOM机制不同，需先排查外部原因。C2-RC-02 (work_mem过大致并发内存消耗)：这是一个可能的诱因，但需要结合配置查看。

### 根因确认 [T+25m]

分析服务器历史监控数据。在进程崩溃前，该CN节点的内存使用呈现特定模式：`shared_buffers`占用稳定，但进程的‘其他内存’（RSS - shared_buffers）持续缓慢增长，最终触发OOM。这提示是动态内存管理问题。检查GaussDB内存配置参数。通过备份的postgresql.conf文件或从其他正常CN节点获取配置进行对比。

**确认根因**: A4-RC-04
**证据**: 执行命令 `gs_guc check -I all -N <故障CN主机名> -D $GAUSSDATA -c "max_process_memory"` 并对比历史变更记录发现，该故障CN的`max_process_memory`参数曾被误修改为‘8GB’，而该服务器物理内存为64GB，其他正常CN节点此参数设置为‘48GB’。`max_process_memory`限制了单个数据库进程可用的动态内存总量。当并发执行多个需要较大work_mem的查询时，进程内部的内存上下文在达到此硬限制后会进行激烈地内存回收和再申请，产生大量碎片和管理开销，导致RSS持续增长且无法有效释放，最终被系统OOM Killer判定为消耗内存过多的进程而杀死。

### 修复措施

修正错误的CN配置参数，并重启CN服务。

**修复操作**:

- 1. 使用 gs_guc set -I all -N <故障CN主机名> -D $GAUSSDATA -c "max_process_memory=48GB" 命令将参数修正为合理值（通常为 (物理内存 - shared_buffers - 系统预留) * 0.8）。
- 2. 使用 cm_ctl start -n <故障CN节点名> 启动该CN节点。
- 3. 启动后，通过gsql连接并观察 `dbe_perf.session_memory` 视图，确认内存使用恢复正常。
- 4. 建立配置变更审核流程，防止此类误操作再次发生。
