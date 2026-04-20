# 分布式集群因少数派DN网络中断及CN连接池过载导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-03** → **OB-039**: 少数派DN（例如DN2）与集群管理器（CM）及其他DN之间的网络链路中断，导致CM无法收到该DN的心跳包，连续多次心跳检测失败。
- **OB-039** → **OB-040**: CM在连续检测到DN2心跳超时后，根据集群仲裁规则，判定该DN节点故障，将其标记为下线状态。
- **OB-040** → **OB-043**: 由于集群中仍有超过半数的DN节点（例如DN1和DN3）在线，集群未完全不可用，但CM将集群状态切换为降级运行模式，部分数据分片因DN2下线而无法提供读写服务。
- **OB-043** → **OB-004**: 应用查询涉及的数据分布在所有DN上，部分查询因无法访问DN2上的数据分片而失败或需要重路由，导致整体查询响应时间升高和部分查询超时。
- **B1-RC-10** → **OB-015**: 应用端连接池配置过大，在业务高峰时段，大量并发连接涌入CN，导致CN的活跃线程数迅速达到max_connections配置上限。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的连接请求无法立即获得处理线程，只能在CN的线程池队列中等待，造成队列积压。
- **OB-014** → **OB-005**: 队列中的查询请求需要等待前面的查询释放线程资源后才能开始执行，导致这些查询在`pg_stat_activity`中长时间处于‘idle in transaction’或‘active’但无实际进展的状态。
- **OB-005** → **OB-004**: 大量查询在队列中等待或执行缓慢，直接导致应用端感知到的平均查询响应时间异常升高，触发应用超时告警。

## 误导假设

### 假设 1: A2-RC-02 — 少数派DN磁盘故障

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 通过gs_ssh工具登录到疑似故障的DN2节点，检查操作系统日志（/var/log/messages）未发现磁盘I/O错误或SMART告警。使用`df -h`和`iostat -x 1`命令查看，磁盘空间充足，I/O利用率正常。进一步检查GaussDB日志（`$GAUSSLOG/pg_log/dn_6001/postgresql-*.log`），未发现数据页读取失败、文件打开错误等与磁盘损坏相关的日志。

### 假设 2: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 检查所有在线DN（DN1, DN3）的内存使用情况。通过`gsql`连接CN，查询`dbe_perf.session_memory`和`dbe_perf.memory_node_detail`视图，未发现单个会话或节点内存异常暴涨。同时，查看操作系统监控，故障时段DN1和DN3的`gs_dbmaster`进程内存占用（RSS）稳定，未触发OOM。排除因DN内存溢出导致进程崩溃或性能骤降的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务接口响应时间从平均50ms飙升至5秒以上，大量查询超时，用户投诉激增。监控大盘显示数据库集群平均响应时间曲线出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录运维平台，查看集群整体状态和资源使用情况。

**观察到的现象**: OB-043, OB-040, OB-015

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM pgxc_node;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: `cm_ctl query`显示集群状态为`Degraded`。`pgxc_node`查询发现node2 (DN2)的状态为`Unknown`，而其他DN节点状态正常。CPU使用率总体不高，但CN节点的线程数接近上限。

**考虑的假设**: A2-RC-02, A1-RC-01
**排除的假设**: A2-RC-02 (通过检查DN2 OS及DB日志无磁盘错误), A1-RC-01 (通过内存视图及OS监控排除内存突增)

### 排查过程 [T+15m]

聚焦于DN2下线原因和CN高并发问题。检查CM日志和网络连通性。同时分析CN的会话堆积情况。

**观察到的现象**: OB-039, OB-014, OB-005

**执行的命令**:

```sql
tail -100 $GAUSSLOG/cm/cm_agent/run.log | grep -A5 -B5 'DN_6002'
```

```sql
ping -c 5 <DN2_IP>
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
netstat -an | grep :8000 | wc -l
```

**关键发现**: 1. CM日志显示连续出现`heartbeat timeout for DN_6002`告警。从CM节点无法ping通DN2的IP地址。2. CN上`pg_stat_activity`显示大量`active`和`idle in transaction`状态会话。`thread_wait_status`显示许多会话在等待`ThreadPool`。3. 应用服务器到CN端口（8000）的连接数异常高，超过800。

**考虑的假设**: A2-RC-03, B1-RC-10

### 根因确认 [T+25m]

联合网络团队排查，并与应用团队确认连接池配置。

**确认根因**: A2-RC-03, B1-RC-10
**证据**: 1. 网络团队确认，承载DN2业务流量的物理交换机端口因误配置STP导致阻塞，造成DN2网络隔离。这是`A2-RC-03`的直接证据。2. 与应用团队确认，其在近期发布中错误地将数据库连接池最大大小从200调整为1000，导致业务高峰时瞬间建立大量连接，耗尽了CN的线程资源。这是`B1-RC-10`的直接证据。两个根因独立发生，但共同作用导致查询响应时间异常升高：网络中断导致部分查询失败/重试，增加了系统负载和复杂度；连接池过载则直接导致CN处理能力下降，加剧了查询排队。

### 修复措施

分步实施修复，先恢复服务，再优化配置。

**修复操作**:

- 1. 网络团队修复交换机配置，恢复DN2网络连通性。
- 2. 使用`cm_ctl start -n DN_6002`命令启动DN2，并观察其同步状态直至正常。
- 3. 联系应用团队紧急回滚连接池配置至200，并重启应用。
- 4. 临时增加CN的`max_connections`至1500以缓解当前连接压力（后续需优化）。
- 5. 验证集群状态恢复为`Normal`，查询响应时间回落至正常水平。
