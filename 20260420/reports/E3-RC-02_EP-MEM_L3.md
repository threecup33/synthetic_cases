# 网络中断触发备份节点失联，连锁反应致集群降级与OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-02** → **OB-039**: DBA在备DN节点执行`gs_basebackup`进行物理备份时，网络突发中断，导致该节点与集群管理器（CM）及其他DN节点之间的心跳包无法送达，CM连续检测到心跳超时。
- **OB-039** → **OB-040**: CM（`cm_ctl`）在连续多个心跳周期内未收到备DN的响应，根据集群仲裁规则，判定该备DN节点已故障下线，并更新集群状态。
- **OB-040** → **OB-043**: 由于一个备DN被判定下线，集群可用副本数减少，但主DN仍存活，集群自动进入降级运行状态，以保护数据一致性，此时部分数据分片的副本数可能不满足高可用要求。
- **OB-043** → **OB-018**: 集群降级状态触发业务监控告警，应用运维人员尝试通过管理平台批量执行状态检查SQL，这些查询因网络问题部分超时但未释放连接，同时新的检查请求持续涌入，导致`pg_stat_activity`中积累大量`active`状态的查询会话。
- **OB-018** → **OB-019**: 每个`active`的数据库连接（gsql会话）都会占用一定的内存（如排序、缓存）。短时间内大量连接堆积，导致数据库进程总内存占用急剧攀升，最终触发操作系统OOM Killer，选择并终止占用内存较大的数据库子进程以释放内存。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: DBA检查了运维操作（`gs_basebackup`）开始前的日志。在`$GAUSSLOG/pg_log/postgresql-*.log`中，备份启动时刻的日志显示`starting base backup`，并无`WARNING`或`ERROR`提示磁盘空间、权限等前置条件失败。同时，使用`df -h`和`ls -ld`命令验证了备份目标路径的磁盘空间和权限，均正常。因此，运维操作本身已启动，并非在环境检查阶段失败。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1）主机内存使用率超过95%，swap使用率快速上升；2）随后告警显示数据库节点`dn_6002`有进程被OOM Killer终止。DBA登录服务器，在`/var/log/messages`中确认存在`"Out of memory: Killed process <pid> (gaussdb)"`的日志条目。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA首先排查数据库内存使用情况。使用`gsql`连接CN，查询`dbe_perf.session_memory`和`pg_stat_activity`，发现大量来自同一管理IP的`active`查询，内容为`SELECT count(*) FROM pg_tables`等简单检查语句，且状态持续数分钟未变。同时，`cm_ctl query`命令显示集群状态为`Degraded`，节点`dn_6002`状态为`Down`。

**观察到的现象**: OB-018, OB-040, OB-043

**执行的命令**:

```sql
tail -100 /var/log/messages | grep -i oom
```

```sql
gsql -d postgres -c "SELECT count(*), state, client_addr FROM pg_stat_activity GROUP BY state, client_addr;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. OOM Killer确实杀死了gaussdb进程。2. 存在大量来自管理网段的`active`会话。3. 集群处于降级状态，备DN `dn_6002`已下线。

**考虑的假设**: E3-RC-01, E3-RC-02, A1-RC-05
**排除的假设**: A1-RC-05 (DN进程内存泄漏累积)：被排除，因为`dn_6002`是备节点，负载很低，且OOM发生在主CN节点，与备DN的内存泄漏关联性弱。

### 根因确认 [T+25m]

DBA登录故障备DN `dn_6002`进行检查。发现`gaussdb`进程已重启，查看其`pg_log`发现重启前最后一条日志是`"base backup completed"`，但紧接着是大量`"could not receive data from client: Connection reset by peer"`和CM的心跳超时警告。检查系统网络日志`/var/log/messages`，发现在备份开始后不久，该节点所在机架的网络交换机端口有`"link flapped"`记录。同时，管理平台日志显示，在集群状态变为`Degraded`后，平台自动发起了一轮对所有数据库节点的批量健康检查（大量并发查询）。

**确认根因**: E3-RC-02
**证据**: 1. 网络交换机日志证实了在特定时间点发生了网络端口抖动/中断。2. 数据库日志显示，网络中断发生在`gs_basebackup`命令执行过程中，导致该DN与CM及主DN的心跳中断。3. 时间线吻合：网络中断 -> CM心跳超时（OB-039） -> DN被标记下线（OB-040） -> 集群降级（OB-043） -> 管理平台触发海量健康检查（OB-018） -> CN节点内存耗尽触发OOM（OB-019）。

### 修复措施

1. 立即联系网络团队修复交换机端口不稳定问题。2. 在管理平台中，将集群状态告警与自动执行的批量健康检查脚本解耦，改为仅发送告警通知，由人工介入确认。3. 优化健康检查逻辑，使用连接池并设置合理的查询超时（`statement_timeout`）。4. 待网络稳定后，通过`cm_ctl start -n dn_6002`命令重新启动该备DN，使其重新加入集群并同步数据。

**修复操作**:

- 修复底层网络硬件故障
- 修改管理平台告警联动策略，禁用自动批量健康检查
- 为管理查询设置`set statement_timeout='10s'`
- 使用`cm_ctl start`恢复下线节点
