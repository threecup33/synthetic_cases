# 分布式GaussDB集群因单DN磁盘坏块导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: DN数据盘出现坏块，导致数据库进程在尝试读写损坏的数据页时发生I/O错误，进程崩溃退出。
- **OB-056** → **OB-039**: DN进程异常退出后，集群管理器（CM）无法通过心跳机制检测到该DN的存活状态，导致连续多次心跳探测失败。
- **OB-039** → **OB-040**: CM在连续多次心跳超时后，根据集群仲裁规则，判定该DN节点已下线，并更新集群状态。
- **OB-040** → **OB-043**: 由于故障的DN属于少数派（例如，3副本中的1个），CM将集群状态切换为降级运行模式，允许剩余的健康DN继续提供服务，但数据冗余度降低。
- **OB-043** → **OB-004**: 集群降级后，原本由故障DN承载的数据分片（shard）变为不可用。当查询路由到CN，CN需要访问该分片时，CN会因无法连接到该DN而等待超时或重试，导致整体查询响应时间显著升高。

## 误导假设

### 假设 1: A2-RC-03 — 少数派DN网络中断

- 支持该假设的 OB: OB-039, OB-040, OB-043
- 排除证据: DBA通过SSH登录到故障DN所在物理机，发现可以正常登录。在DN主机上执行 `ping` 和 `traceroute` 命令测试到CM及其他DN的网络连通性，结果正常。同时，检查DN主机上的网络接口状态和系统日志（/var/log/messages），未发现网络接口down或大量丢包的记录。这排除了网络中断导致心跳超时的可能。最终，在DN的 `pg_log` 目录下的日志中发现了数据文件读取I/O错误的记录，将怀疑方向转向存储层。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控系统触发大量慢查询告警，DBA收到用户投诉称核心交易页面加载超时。通过gsql连接到集群CN节点，执行简单查询 `SELECT count(*) FROM large_transaction_table;` 发现响应时间从平时的秒级延长至数十秒，并间歇性报连接超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查CN和DN的负载。在CN上查询 `dbe_perf.session_stat` 发现大量会话状态为‘active’，但执行时间很长。怀疑有资源争抢或节点故障。使用 `cm_ctl query` 命令查看集群状态。

**观察到的现象**: OB-043, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, node_type, status, synchronous_standby_names FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: `cm_ctl query` 显示集群状态为 `Degraded`。详细视图显示DN3（IP: 192.168.1.3）的状态为 `Down`。其他DN和CN状态为 `Normal`。

**考虑的假设**: A2-RC-03, A2-RC-02
**排除的假设**: A2-RC-03 (通过后续网络检查排除)

### 根因确认 [T+25m]

登录到故障DN3主机进行深入排查。首先尝试查看DN进程和日志。发现gaussdb进程已不存在。检查启动日志和运行日志。

**执行的命令**:

```sql
ssh 192.168.1.3 "ps aux | grep gaussdb"
```

```sql
ssh 192.168.1.3 "tail -100 /gaussdb/data/dn1/pg_log/postgresql-$(date +%Y-%m-%d).log"
```

**确认根因**: A2-RC-02
**证据**: 在DN3的 `pg_log` 中发现了关键错误日志：`PANIC: could not read block 28471 in file "base/16384/25689.1": read only 0 of 8192 bytes` 和 `FATAL:  the database system is not accepting connections`。这表明数据库进程因无法从磁盘读取特定数据块而崩溃。进一步使用 `smartctl` 检查该数据盘，发现 `Reallocated_Sector_Ct` (重映射扇区计数) 和 `Current_Pending_Sector` (当前待处理扇区) 属性值异常高，确认存在物理坏块。

### 修复措施

由于是少数派DN故障且集群已降级运行，优先保障业务。1. 联系基础设施团队更换故障磁盘。2. 使用 `cm_ctl set --mode single --node DN3` 将故障节点设置为单机模式。3. 从健康副本（如DN1）使用 `gs_basebackup` 进行数据全量恢复至新磁盘。4. 恢复完成后，使用 `cm_ctl switch --recover --node DN3` 命令将DN3重新加入集群，同步数据。5. 观察 `cm_ctl query` 直到集群状态恢复为 `Normal`。

**修复操作**:

- 更换故障磁盘硬件
- 以单机模式启动故障DN
- 使用gs_basebackup从健康副本恢复数据
- 将恢复后的DN重新加入集群
