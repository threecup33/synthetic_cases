# 静态内存配置超限触发OOM，导致分布式集群不可用与复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `work_mem` = `1GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: shared_buffers(32GB) + work_mem(1GB) * 并发连接数(50) 的静态配置总和远超过物理内存(64GB)。当业务并发查询启动，数据库进程申请的内存总量超过系统可用内存，触发Linux OOM Killer。
- **OB-019** → **OB-056**: OOM Killer根据评分机制，选择内存占用最高的GaussDB DN主进程进行强制终止，导致该DN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器(CM)通过心跳检测发现DN主进程消失，连续多次心跳超时后，CM将该DN标记为下线状态。
- **OB-040** → **OB-041**: 在分布式集群中，多数派DN下线导致集群无法满足多数派存活条件，CM触发集群状态切换，集群进入不可用状态，停止所有读写服务。
- **OB-041** → **OB-034**: 集群进入不可用状态后，主备复制链路（WAL sender/receiver）被强制中断。监控系统在状态切换前检测到的最后现象是复制延迟持续升高，随后告警。切换后，备库无法接收新的WAL日志，延迟持续为最大值。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-019, OB-056
- 排除证据: 排查发现，在故障发生前，业务负载平稳，`dbe_perf.session_memory`视图未显示异常的内存会话。`/var/log/messages`中的OOM日志显示，被kill的进程在启动后不久内存使用量就迅速逼近配置上限，而非在运行中缓慢增长，符合静态配置超限的特征。同时，检查`postgresql.conf`确认了`shared_buffers`和`work_mem`的配置值之和已超过物理内存。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“主备复制延迟持续升高”告警，随后在1分钟内连续收到“集群状态异常”、“服务不可用”告警。通过gsql尝试连接任意CN节点均失败。

**观察到的现象**: OB-034, OB-041, OB-042

### 排查过程 [T+5m]

通过运维跳板机登录集群管理节点，使用cm_ctl查询集群状态。发现一个DN节点状态为Down，集群状态为Unavailable。检查该异常DN节点的操作系统日志。

**观察到的现象**: OB-040, OB-041, OB-019, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ssh db_node_2 "sudo tail -100 /var/log/messages"
```

**关键发现**: cm_ctl显示DN2状态为Down。操作系统日志显示在告警时间点有内核OOM Killer记录，杀死了GaussDB进程。初步怀疑是内存问题。

**考虑的假设**: A1-RC-01, A1-RC-06
**排除的假设**: A1-RC-01 (通过分析内存使用模式和配置文件排除)

### 根因确认 [T+20m]

进一步分析故障DN的数据库配置和系统资源。计算静态内存配置的理论占用，并与物理内存对比。

**执行的命令**:

```sql
ssh db_node_2 "cat /gaussdb/data/dn1/postgresql.conf | grep -E '(shared_buffers|work_mem|max_connections)'"
```

```sql
free -h
```

**确认根因**: A1-RC-06
**证据**: 故障DN配置为：shared_buffers=32GB，work_mem=1GB，max_connections=500。物理内存为64GB。仅shared_buffers就占用一半内存，当并发50个中等复杂查询（每个可能用到work_mem）时，理论内存需求已达 32GB + 1GB*50 = 82GB，远超64GB物理内存。这导致数据库进程启动后，在业务压力下迅速触发系统OOM。

### 修复措施

调整数据库内存参数配置，重启受影响DN，恢复集群。

**修复操作**:

- 1. 临时调整故障DN的work_mem为256MB，降低单查询内存上限。
- 2. 使用cm_ctl start -n dn2 启动下线的DN节点。
- 3. 观察集群状态恢复为Normal，复制延迟消失。
- 4. 制定长期优化方案：根据业务实际并发模式和内存使用监控，重新评估并设置合理的shared_buffers、work_mem及连接池大小。
