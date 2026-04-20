# 分布式GaussDB集群因DN进程内存泄漏相继崩溃导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-05** → **OB-056**: DN进程因内存泄漏导致其占用的内存持续增长，最终超出操作系统或数据库进程的内存限制，触发OOM Killer或进程自身因内存分配失败而崩溃，表现为进程异常退出。
- **OB-056** → **OB-041**: 在分布式部署（一主两备）中，当多数派（两个）DN进程因相同原因（内存泄漏）相继异常退出后，集群无法维持多数派在线，CM（Cluster Manager）检测到多数派DN下线，判定集群无法提供读写服务，从而将集群状态置为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出严重告警，提示GaussDB集群状态为不可用（Unavailable）。业务应用反馈所有数据库连接均失败，提示无法连接到数据库。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具cm_ctl检查集群状态，确认集群确实已不可用。然后登录到各个数据库节点，检查DN进程状态和操作系统日志。

**观察到的现象**: OB-056, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gsql -p 25308 -d postgres -c "select * from pg_stat_get_thread();"
```

```sql
tail -100 /var/log/messages
```

```sql
ps aux | grep gaussdb | grep -v grep
```

```sql
dmesg | tail -50
```

**关键发现**: 1. cm_ctl查询显示集群状态为'Unavailable'，DN1和DN2状态为'Down'，DN3状态为'Primary'但已失联。
2. 在DN1和DN2所在节点上，gaussdb进程已不存在。
3. 操作系统日志（/var/log/messages）显示，在告警前约30分钟和15分钟，分别有来自内核的日志'Out of memory: Killed process [gaussdb pid]'，对应DN2和DN1进程被OOM Killer杀死。
4. 在幸存的DN3节点上，通过gsql连接本地DN查询线程状态，发现大量会话处于'idle'或'active'状态，但系统负载极高。

**考虑的假设**: A1-RC-01, A1-RC-03, A1-RC-05
**排除的假设**: A1-RC-01 (DN工作负载内存突增超出上限): 检查DN3的当前活动会话和历史监控，未发现异常高内存消耗的查询。排除突发业务负载导致。, A1-RC-03 (存储介质硬件故障): 检查两个故障节点的磁盘SMART信息及文件系统，未发现坏块或I/O错误日志。排除硬件故障。

### 根因确认 [T+45m]

聚焦于进程内存泄漏的可能性。检查故障节点上GaussDB的日志，并分析进程崩溃前的内存使用趋势。

**确认根因**: A1-RC-05
**证据**: 1. 查看故障节点DN1和DN2的pg_log日志，在进程退出前，均发现有大量重复的警告日志 'WARNING:  memory usage is too high, current memory used: XXX MB'，且该数值在进程生命周期内呈现单调上升趋势，即使在业务低峰期也未回落。
2. 调取历史监控数据，绘制两个故障DN进程的'进程常驻内存集(RSS)'曲线，显示其RSS在超过24小时的时间内持续缓慢增长，从初始的约10GB增长到崩溃前的接近30GB（接近max_process_memory配置32GB），而同期业务负载平稳。这种与负载解耦的持续增长是内存泄漏的典型特征。
3. 对比A1-RC-06（静态配置超限），本环境max_process_memory配置为32GB，物理内存为64GB，配置未超过物理内存上限。

### 修复措施

1. 紧急重启所有DN节点以恢复集群服务。2. 收集故障DN的核心转储文件和完整日志，提交给研发团队分析内存泄漏的具体代码位置。3. 在修复补丁发布前，在监控中增加对DN进程RSS的持续增长告警，并制定计划性重启策略。

**修复操作**:

- cm_ctl restart -D /gaussdb/data/dn1
- cm_ctl restart -D /gaussdb/data/dn2
- cm_ctl restart -D /gaussdb/data/dn3
- cm_ctl query -Cvd (确认集群状态恢复为Normal)
- 收集 /gaussdb/data/dn*/pg_log/*.log 和 /var/log/messages 相关日志
- 联系研发并提供core dump文件进行分析
