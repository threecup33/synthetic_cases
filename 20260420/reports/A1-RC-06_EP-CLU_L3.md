# GaussDB分布式集群因内存参数配置过高导致启动时OOM，引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `64GB`
  - `work_mem` = `1GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: 数据库实例启动时，根据静态配置的shared_buffers和work_mem等参数预分配内存。当这些参数总和超过物理内存上限时，数据库进程在启动或运行初期即会因内存申请失败而触发操作系统的OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer被触发后，会强制终止占用内存最多的进程以释放内存。在GaussDB集群中，DN进程（gaussdb）通常占用内存最多，因此会被OOM Killer强制杀死，导致进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控DN进程状态。当DN进程被OOM Killer杀死后，CM无法收到该DN的心跳响应，经过连续多次检测失败后，CM会判定该DN下线，并记录此事件。
- **OB-040** → **OB-039**: 在分布式部署中，当多个DN节点因相同的内存配置问题相继被OOM Killer杀死后，CM会检测到多个DN同时下线。这些DN的心跳全部中断，表现为多个DN心跳连续超时。
- **OB-039** → **OB-041**: GaussDB分布式集群依赖多数派DN存活来保证数据一致性。当多个DN（超过半数）因心跳超时被CM判定下线后，集群无法形成多数派，导致整个集群无法提供读写服务，进入不可用状态。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-019, OB-056
- 排除证据: 通过检查系统日志（/var/log/messages）和数据库日志（pg_log/），发现OOM Killer触发的时间点与数据库实例启动时间点几乎重合，而非业务高峰运行期。同时，查询dbe_perf.session_memory和dbe_perf.session_stat视图，在故障发生前并无活跃会话内存使用量激增的记录。这表明内存耗尽发生在进程启动初期，而非运行时负载突增所致。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产环境GaussDB集群状态为“不可用”。所有业务应用均报告连接数据库失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具cm_ctl检查集群状态，发现三个DN节点中有两个状态为“Down”。尝试通过gsql连接任一CN节点均失败。登录服务器检查CM日志和DN日志。

**观察到的现象**: OB-040, OB-039, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h localhost -p 25308 -d postgres -U omm -c 'select 1;'
```

```sql
tail -100 /var/log/cm/cm_agent.log
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl query显示DN1和DN2状态为Unknown，CM日志显示这两个DN的心跳已连续丢失。DN日志在显示完启动参数后突然中断，无后续错误信息。系统日志（/var/log/messages）中发现了关键条目：'Out of memory: Killed process xxx (gaussdb)'。

**考虑的假设**: A1-RC-01, A1-RC-06
**排除的假设**: A1-RC-01：检查日志时间戳和会话内存历史记录，排除了运行时负载突增的可能。

### 根因确认 [T+25m]

聚焦于静态配置问题。检查故障DN的配置文件postgresql.conf，并计算其理论内存占用。同时检查服务器物理内存总量。

**确认根因**: A1-RC-06
**证据**: 服务器物理内存为64GB。故障DN的postgresql.conf中配置为：shared_buffers = 64GB，work_mem = 1GB，max_connections = 1000。仅shared_buffers一项就已试图占用全部物理内存，未给操作系统、进程自身其他内存结构（如锁表、WAL缓冲区）以及work_mem留出空间。启动时内存申请总和远超物理内存上限，直接触发OOM Killer。通过命令 `gs_guc check -I all -N all -c 'shared_buffers' -c 'work_mem'` 确认所有DN配置一致。

### 修复措施

动态调整数据库内存参数，并重启集群。

**修复操作**:

- 1. 使用gs_guc工具在线修改内存参数：`gs_guc set -I all -N all -c 'shared_buffers=32GB'` 和 `gs_guc set -I all -N all -c 'work_mem=128MB'`。
- 2. 使用cm_ctl命令逐个重启之前下线的DN节点：`cm_ctl restart -n dn1` 和 `cm_ctl restart -n dn2`。
- 3. 使用cm_ctl query确认所有节点状态恢复为Normal。
- 4. 通知业务方恢复连接，并验证业务查询。
