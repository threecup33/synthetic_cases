# 分布式GaussDB集群因内存参数静态配置过高触发OOM导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `4GB`
  - `max_connections` = `100`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: 数据库启动时，shared_buffers和work_mem的静态配置值总和超过了物理内存上限，导致数据库进程在初始化内存池时即申请大量内存，触发操作系统的OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer强制终止了主DN的gaussdb进程，导致该数据节点进程异常退出。
- **OB-056** → **OB-039**: 主DN进程退出后，集群管理器（CM）无法收到该DN的心跳，导致连续心跳超时。在分布式架构中，多个DN（构成多数派）因相同配置问题相继被OOM Killer终止，从而出现多个DN心跳超时。
- **OB-039** → **OB-041**: 由于多数派DN（超过半数）心跳超时并下线，集群无法维持法定多数（quorum），根据分布式一致性协议（如Paxos），集群整体进入不可用状态，拒绝所有读写请求。
- **OB-041** → **OB-004**: 集群进入不可用状态后，客户端发起的查询请求要么被直接拒绝，要么在CN节点等待DN响应时超时，从应用视角观察到的现象就是查询响应时间异常升高或完全失败。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-019, OB-056
- 排除证据: 通过检查系统日志（/var/log/messages）发现OOM Killer触发时间点与数据库服务启动时间点完全吻合，而非业务高峰时段。同时，查询dbe_perf.session_memory和dbe_perf.session_stat视图，在故障发生前并无活跃会话内存使用量激增的记录。这表明内存耗尽发生在进程启动初始化阶段，而非运行时工作负载导致。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，监控系统告警显示核心业务接口平均响应时间从50ms飙升至5秒以上，大量请求超时。DBA接到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先尝试连接数据库进行初步检查。使用gsql连接CN节点，发现连接缓慢但最终成功。执行简单查询`SELECT 1;`也异常缓慢。检查集群状态。

**观察到的现象**: OB-041

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: pgxc_node显示所有DN节点状态为'unknown'。cm_ctl查询显示集群状态为'Unavailable'，且DN1、DN2、DN3的状态均为'Down'。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联) 被初步排除，因为登录各物理服务器网络连通性测试正常，且CM与DN部署在同一节点，本地心跳也应失败。

### 排查过程 [T+15m]

DBA登录到其中一个DN节点（DN1）进行检查。首先查看数据库进程和日志。

**观察到的现象**: OB-019, OB-056

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
sudo journalctl -k --since "10 minutes ago" | grep -i kill
```

**关键发现**: gaussdb进程不存在。数据库日志最后显示正在启动。操作系统内核日志（journalctl）显示在数据库启动时间点有OOM Killer记录，杀死了gaussdb进程，原因是`out of memory`。这提示了内存问题。同时，另外两个DN节点（DN2, DN3）的检查结果完全相同。

**考虑的假设**: A1-RC-01

### 根因确认 [T+25m]

基于三个DN同时被OOM Killer杀死这一现象，DBA怀疑是静态配置问题。检查数据库参数配置文件，并与服务器物理内存进行对比。

**执行的命令**:

```sql
free -h
```

```sql
cat /gaussdb/data/dn1/postgresql.conf | grep -E "shared_buffers|work_mem|max_connections"
```

**确认根因**: A1-RC-06
**证据**: 服务器物理内存为48GB。配置文件显示`shared_buffers = 32GB`，`work_mem = 4GB`，`max_connections = 100`。进行理论计算：单个连接在极端情况下可能占用 work_mem，但更关键的是shared_buffers是启动时预分配。32GB的shared_buffers加上其他进程开销（WAL buffer, lock space等）已接近物理内存。当三个DN节点同时启动时，每个节点都试图分配32GB共享内存，严重挤占操作系统和其他进程内存，直接触发OOM Killer。此配置在测试环境（内存更大）可行，但错误部署到生产环境（内存较小）导致启动即崩溃。

### 修复措施

调整内存参数配置，并重启集群。

**修复操作**:

- 1. 计算可用内存，将`shared_buffers`调整为16GB，`work_mem`调整为256MB。
- 2. 使用`gs_guc reload`命令动态调整参数（对于shared_buffers需重启生效）。
- 3. 使用`cm_ctl start`命令重新启动整个集群。
- 4. 验证集群状态和业务查询恢复正常。
- 5. 建立配置变更检查和审核流程，防止类似问题。
