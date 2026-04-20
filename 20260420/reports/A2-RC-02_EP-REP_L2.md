# 分布式集群因DN磁盘故障导致复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: DN所在节点的磁盘发生物理故障（如坏道），导致数据库进程（gaussdb）在尝试读写数据文件或WAL日志时遭遇I/O错误，进程因无法继续运行而崩溃退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控各DN进程状态。当DN进程异常退出后，CM无法收到该DN的心跳响应，在连续多次心跳超时后，CM会判定该DN节点已下线，并更新集群状态。
- **OB-040** → **OB-034**: 在分布式架构中，一个DN下线后，其负责的数据分片变为不可用状态。所有涉及该分片的查询（包括跨DN的复制流）都将被阻塞或失败，导致主备间的数据同步流中断，复制延迟（sent_lsn与replay_lsn的差值）开始持续累积并升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群主备复制延迟（replication lag）持续升高，已超过设定的5分钟阈值。告警信息显示延迟主要集中在一个特定的数据分片（Shard）上。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录到主CN节点，使用gsql连接数据库，首先检查集群状态和复制延迟详情。

**观察到的现象**: OB-040, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pgxc_get_senders_catchup_time;"
```

```sql
gsql -d postgres -c "SELECT node_name, node_type, node_host, status FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 查询显示，DN3节点的状态为'Down'。pgxc_get_senders_catchup_time视图显示，所有流向DN3备机的WAL发送流状态为'catchup'，但catchup_time持续增长。CM查询结果确认DN3已下线。

**考虑的假设**: A2-RC-03, A2-RC-02
**排除的假设**: A2-RC-03：初步怀疑网络中断。但通过SSH登录DN3主机成功，且ping测试DN3的网络IP正常，排除了网络层完全中断的可能性。

### 根因确认 [T+15m]

登录到故障的DN3主机，检查数据库进程日志和操作系统日志，以确定DN进程退出的具体原因。

**确认根因**: A2-RC-02
**证据**: 1. 检查GaussDB日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log），发现大量'I/O error'和'could not read block'错误，指向特定的数据文件。
2. 检查操作系统日志（/var/log/messages），发现内核报告对应磁盘设备的S.M.A.R.T.故障预警和I/O超时错误。
3. 尝试手动启动DN进程失败，gs_ctl start命令报错，提示无法打开或读取基础数据文件。综合日志信息，确认为磁盘物理故障导致DN进程无法运行而退出。

### 修复措施

由于是少数派DN故障，集群处于降级运行状态（OB-043），业务部分功能受影响但整体可用。立即执行故障恢复流程。

**修复操作**:

- 1. 联系基础设施团队，确认并更换故障磁盘。
- 2. 从其他健康节点使用gs_basebackup工具，在新的存储上重建故障的DN3实例。
- 3. 使用cm_ctl工具将重建好的DN3重新加入集群：`cm_ctl switchover -n 3`（或根据具体场景使用restart）。
- 4. 监控集群状态直至DN3同步完成，复制延迟降为0，集群恢复完整状态。
- 5. 对故障磁盘进行坏道检测和硬件诊断报告归档。
