# CM配置错误导致集群无主，业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）的配置文件中，`vote_count`参数被误配置为大于实际DN节点数，导致选主算法无法达成多数派共识，选主流程反复启动但始终无法完成。
- **OB-044** → **OB-045**: 由于选主流程无法完成，集群中没有任何一个DN节点能够成功晋升为主DN，整个集群长时间处于没有主节点的状态，即无主状态。
- **OB-045** → **OB-004**: 集群处于无主状态，所有写入请求和需要主DN协调的复杂查询都无法被处理。客户端连接虽然能建立，但提交的查询会长时间等待或重试，最终表现为响应时间异常升高甚至超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，显示核心交易接口响应时间（P99）从正常的50ms飙升至10秒以上，大量请求超时。DBA通过gsql连接CN节点，执行简单查询`SELECT 1;`响应正常，但执行涉及业务表的查询（如`SELECT COUNT(*) FROM orders;`）则长时间无返回，最终超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查CN和DN节点的运行状态。使用cm_ctl工具查询集群状态，发现集群状态异常。

**观察到的现象**: OB-041, OB-045

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status, synchronous_standby_names FROM pgxc_node;"
```

**关键发现**: `cm_ctl query`结果显示集群状态为`Unavailable`，且三个DN节点的角色均为`Unknown`，没有显示Primary节点。`pgxc_node`视图显示所有DN节点状态为`Normal`，但无法得知主备关系。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01（网络抖动致选主超时）：检查操作系统日志（/var/log/messages）和集群日志（/gaussdb/app/data/coordinator1/pg_log/），未发现网络接口丢包或瞬间中断的记录。使用`ping`和`cm_ctl check -B`检查节点间网络连通性，结果均正常。, A3-RC-02（备DN同步落后超阈值致接管被拒）：检查各DN的pg_log，未发现因同步落后（如`WAL`差距过大）而被拒绝接管的日志。通过`gsql`直连各DN端口查询`pg_stat_get_wal_senders()`和`pg_stat_get_wal_receiver()`，显示复制链路正常，无严重延迟。

### 根因确认 [T+25m]

排除网络和同步问题后，怀疑CM自身配置或状态异常。检查CM的配置文件和运行日志。

**确认根因**: A3-RC-03
**证据**: 1. 查看CM的配置文件`/gaussdb/app/cm/cm_server/cm_server.conf`，发现参数`vote_count = 4`。而实际集群只有3个DN节点。
2. 查看CM Server日志`/gaussdb/app/cm/cm_server/cm_server-*.log`，发现大量重复的选举日志：`[FATAL] can‘t get majority vote, vote_count=4, alive_nodes=3`。这表明由于`vote_count`配置错误（要求4票多数），而存活节点只有3个，永远无法满足选举条件，导致选主流程循环启动并失败，集群无法产生主DN。

### 修复措施

修正CM配置，重启CM服务以恢复集群选举功能。

**修复操作**:

- 1. 停止CM服务：`cm_ctl stop -n all`。
- 2. 备份并修改配置文件：将`/gaussdb/app/cm/cm_server/cm_server.conf`中的`vote_count`参数从`4`改为`2`（对于3节点集群，多数派为2）。
- 3. 启动CM服务：`cm_ctl start -n all`。
- 4. 观察集群状态：`cm_ctl query -Cv`，等待约1分钟后，显示一个DN成功当选为Primary，集群状态恢复为`Normal`。
- 5. 业务验证：应用侧重试超时请求，响应时间恢复正常。
