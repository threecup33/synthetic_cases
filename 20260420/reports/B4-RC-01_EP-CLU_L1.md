# 线程池配置不足导致CM心跳超时触发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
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
  - `thread_pool_size` = `16`
  - `max_connections` = `200`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池大小（thread_pool_size）配置过低，当业务并发连接数超过线程池容量时，所有可用线程被业务会话占用，无法再处理新的连接请求或内部管理任务。
- **OB-015** → **OB-041**: 集群管理器（CM）Agent进程无法从已饱和的线程池中获取线程来执行心跳检测和状态上报任务，导致CM误判DN节点下线，触发集群状态切换，最终使整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到集群状态告警，显示集群状态从“Normal”变为“Unavailable”。通过gs_om -t status --detail命令确认，集群中所有CN节点均无法连接，业务完全中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到其中一个CN节点，尝试使用gsql连接本地数据库，发现连接缓慢且部分连接超时。检查操作系统资源，发现CPU和内存使用率正常，但load average略高。检查CM日志（$GAUSSLOG/cm/cm_agent/），发现大量关于DN节点心跳超时的错误日志，CM认为DN已故障。然而，直接登录DN节点，发现数据库进程运行正常，可以本地连接。

**观察到的现象**: OB-041, OB-039, OB-040

**执行的命令**:

```sql
gs_om -t status --detail
```

```sql
gsql -d postgres -p 25308 -c '\l'
```

```sql
top -b -n 1
```

```sql
tail -100f $GAUSSLOG/cm/cm_agent/run.log
```

**关键发现**: CM Agent日志显示心跳检测超时，但DN进程本身存活。初步怀疑是网络或DN节点资源问题导致心跳无法响应。

**考虑的假设**: A2-RC-03, C1-RC-02
**排除的假设**: A2-RC-03：检查DN节点网络（ping, ss）无丢包和中断。C1-RC-02：DN节点CPU使用率低于50%，排除CPU瓶颈。

### 根因确认 [T+20m]

在DN节点上，检查数据库内部状态。查询dbe_perf.session_stat视图，发现活跃会话数达到160+，远超thread_pool_size的配置。进一步查询发现大量会话状态为‘active’，且执行时间较长。CM Agent的心跳查询（简单的SELECT 1）因无法获取线程而一直处于等待队列中，导致超时。

**确认根因**: B4-RC-01
**证据**: 1. 执行SQL `SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';` 返回结果远大于 `show thread_pool_size;` 的返回值16。
2. 执行SQL `SELECT query FROM dbe_perf.session_stat WHERE application_name LIKE '%CMAgent%' AND state='idle in transaction';` 发现CM Agent的查询会话在等待。
3. 检查postgresql.conf，确认thread_pool_size=16，而业务高峰并发连接数接近max_connections(200)。

### 修复措施

临时重启CM服务无法解决问题，因为根本原因是DN线程池饱和。需先降低业务负载或动态调整线程池配置。

**修复操作**:

- 1. 通过运维接口联系业务方，紧急停止部分非关键批处理任务，降低并发连接数。
- 2. 在DN节点上，使用gs_guc reload命令动态调整thread_pool_size参数至一个更合理的值（如64）：`gs_guc reload -Z datanode -N all -I all -c 'thread_pool_size=64'`。
- 3. 观察CM日志，心跳恢复，集群状态自动恢复为‘Normal’。
- 4. 后续规划：根据业务峰值压力重新评估并静态修改thread_pool_size和max_connections的配置。
