# 容灾倒换因备集群内存不足触发OOM导致复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-05_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-05 — 备集群资源不足无法启动 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `cstore_buffers` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-05 | RC | 备集群资源不足无法启动 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-05** → **OB-019**: 容灾倒换时，备集群的DN节点因内存资源不足（例如，work_mem、shared_buffers等配置与主集群相同，但备集群物理内存更小），在启动并尝试追平主集群WAL日志进行回放时，内存需求激增，触发操作系统的OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer根据其策略（如基于进程内存占用的评分）选择并强制终止了备集群中关键的DN进程（gaussdb），导致该DN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过定期心跳检测发现备集群的DN进程已不存在，连续多次心跳超时后，CM判定该DN节点已下线，并记录此事件。
- **OB-040** → **OB-043**: 在分布式或主备多副本架构下，一个DN下线导致该数据分片（Shard）的可用副本数低于高可用要求（例如，从一主一备变为仅存主本），但集群整体仍能提供部分服务，因此集群状态从“可用”变为“降级运行”。
- **OB-043** → **OB-034**: 集群进入降级运行状态后，主集群的WAL Sender进程无法向已下线的备DN发送WAL日志。对于整个复制流而言，即使其他备DN正常，只要有一个备DN掉线，主集群就必须保留所有WAL日志直到它恢复，这导致主集群上报告的全局复制延迟（sent_lsn与所有备库replay_lsn的最小值之差）持续升高。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA检查了主备集群间的网络连通性（使用ping和telnet测试WAL Sender端口），网络正常。进一步查询主库的`pg_stat_replication`视图，发现WAL Sender进程状态为`streaming`，且`sent_lsn`在持续增长，并未断开（OB-035未发生），排除了网络中断导致延迟的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“主备复制延迟持续升高”告警，显示容灾备集群的复制延迟从几分钟迅速增长到超过1小时，并且延迟曲线无收敛迹象。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录主集群的CN节点，检查复制状态，并初步怀疑是网络问题。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
ping -c 5 <备集群DN_IP>
```

```sql
telnet <备集群DN_IP> <PORT>
```

**关键发现**: `pg_stat_replication`显示所有WAL Sender进程均处于`streaming`状态，但其中一个备DN的`replay_lsn`长时间未更新。网络测试显示主备间IP和端口通信正常。

**考虑的假设**: A5-RC-01
**排除的假设**: A5-RC-01 (通过网络和WAL Sender进程状态检查排除)

### 排查过程 [T+25m]

DBA登录容灾备集群，检查集群状态和问题DN的日志。

**观察到的现象**: OB-043, OB-040, OB-019, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
ssh <问题备DN主机> 'tail -100 /var/log/gaussdb/pg_log/postgresql-*.log'
```

```sql
ssh <问题备DN主机> 'dmesg -T | tail -50'
```

```sql
ssh <问题备DN主机> 'free -h'
```

**关键发现**: 1. `cm_ctl query`显示集群状态为`degraded`，其中一个DN状态为`down`。2. 该DN的数据库日志最后显示进程正在启动和回放WAL。3. 系统dmesg日志中发现有`Out of memory: Killed process xxx (gaussdb)`的记录。4. 备集群DN主机的可用内存远小于主集群对应节点。

**考虑的假设**: A5-RC-05

### 根因确认 [T+40m]

对比主备集群的资源配置和数据库参数，确认根因。

**确认根因**: A5-RC-05
**证据**: 经核查，容灾演练的备集群硬件规格（特别是内存）低于生产主集群。但倒换脚本直接复制了主集群的`postgresql.conf`参数文件，导致备集群DN以超出其物理内存上限的`shared_buffers`、`work_mem`等配置启动。在启动后快速追WAL的回放阶段，内存需求暴增，迅速触发了主机操作系统的OOM Killer，杀死了DN进程。CM随后检测到DN下线，集群进入降级状态，主集群复制延迟因此持续升高。

### 修复措施

调整备集群资源配置和数据库参数，重新启动备集群。

**修复操作**:

- 1. 临时扩容备集群问题节点的内存资源。
- 2. 根据备集群实际硬件资源，调整`postgresql.conf`中的内存相关参数（如`shared_buffers`, `work_mem`, `maintenance_work_mem`），将其设置为安全值。
- 3. 使用`cm_ctl start -n <节点名> -D <数据目录>`命令重新启动下线的DN。
- 4. 监控复制延迟，确认延迟逐渐下降并恢复正常。
- 5. 修订容灾倒换流程，增加对备集群资源与参数配置的预检步骤。
