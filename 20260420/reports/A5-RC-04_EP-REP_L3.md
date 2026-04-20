# 容灾倒换后主备复制延迟持续升高，根因为倒换脚本未完全停止主集群

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-04 — 倒换时主集群未完全停止 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-04 | RC | 倒换时主集群未完全停止 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-04** → **OB-039**: 容灾倒换脚本执行时，仅通过kill -9强制终止了主集群DN进程，但未等待进程完全释放资源并通知CM，导致部分DN进程残留，CM与这些残留进程的心跳通信超时。
- **OB-039** → **OB-040**: CM（Cluster Manager）连续多次检测到与主集群部分DN的心跳超时，根据集群仲裁规则，判定这些DN节点已下线，并更新集群状态。
- **OB-040** → **OB-045**: 由于主集群部分DN被CM判定下线，导致主集群无法满足多数派存活条件，集群失去有效主节点，CM无法完成选主流程，集群进入无主状态。
- **OB-045** → **OB-035**: 集群无主状态下，原主DN（残留进程）与备集群之间的复制链路状态异常，WAL sender进程因无法获取有效的集群状态信息或内部资源冲突而断开连接。
- **OB-035** → **OB-034**: WAL sender进程断开导致主库产生的WAL日志无法持续发送到备库，备库的replay_lsn停滞不前，而主库的sent_lsn持续增长，复制延迟（sent_lsn - replay_lsn）持续升高。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA检查了容灾网络链路：1）使用ping和traceroute命令测试主备集群间网络连通性，结果显示正常且无丢包。2）查询备集群系统视图`dbe_perf.replication_stat`，发现`sender_pid`为NULL，表明备库未连接到任何主库的WAL sender，这更符合主库进程异常而非网络中断（网络中断通常表现为TCP连接异常断开，但sender_pid可能仍存在）。3）检查主备集群防火墙规则，未发现新增的阻断策略。因此排除网络中断原因。

## 诊断过程

### 告警触发 [T+0m]

容灾演练执行倒换操作（将业务从生产集群A切换到容灾集群B）后约5分钟，监控系统触发告警：容灾集群B（新主）与生产集群A（新备）之间的复制延迟持续升高，已超过10GB。业务反馈写入容灾集群B正常，但担心数据不一致风险。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录容灾集群B（新主），首先检查复制状态和网络连通性。

**观察到的现象**: OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT local_role, db_state, sender_sent_location, sender_write_location, sender_flush_location, sender_replay_location, sync_state FROM pg_stat_get_stream_replications();"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.replication_stat WHERE remote_role='Standby';"
```

```sql
ping -c 10 <生产集群A_IP>
```

```sql
traceroute <生产集群A_IP>
```

```sql
gs_ctl query -D /data/gaussdb/data/dn1
```

**关键发现**: 1）查询显示容灾集群B的WAL sender进程状态异常，`sender_pid`为NULL，表明没有活跃的发送进程连接到生产集群A。2）网络测试显示主备集群间网络连通性正常。3）初步怀疑是网络问题导致复制中断。

**考虑的假设**: A5-RC-01
**排除的假设**: A5-RC-01 (通过上述网络测试和进程状态分析排除)

### 排查过程 [T+25m]

排除网络问题后，DBA转向检查生产集群A（原主，现应为备）的状态。尝试连接生产集群A的CN端口，发现连接被拒绝。转而通过运维跳板机直接登录生产集群A主机，检查数据库进程和集群状态。

**观察到的现象**: OB-039, OB-040, OB-045, OB-042

**执行的命令**:

```sql
ssh <生产集群A_host> 'ps aux | grep gaussdb | grep -v grep'
```

```sql
ssh <生产集群A_host> 'cm_ctl query'
```

```sql
ssh <生产集群A_host> 'cm_ctl query -Cvd'
```

```sql
ssh <生产集群A_host> 'netstat -anp | grep :'
```

**关键发现**: 1）发现生产集群A主机上仍存在多个`gaussdb`进程（对应DN），但监听端口不活跃。2）执行`cm_ctl query`显示集群状态为`Unavailable`，详细视图显示部分DN状态为`Down`，部分为`Unknown`，且集群无主（`No primary`）。3）CM日志显示在倒换时间点后，连续出现DN心跳超时告警，随后CM尝试选主但失败。

**考虑的假设**: A5-RC-02, A5-RC-03
**排除的假设**: A5-RC-02 (倒换脚本日志显示参数和路径配置正确)， A5-RC-03 (倒换前检查显示备集群数据已追平，且当前问题是主集群状态异常，而非备库追延迟)

### 根因确认 [T+40m]

结合进程残留和集群无主现象，DBA审查容灾倒换脚本。发现脚本中停止生产集群A的步骤为直接`kill -9` DN进程PID，然后立即返回，未执行`cm_ctl stop`或等待CM同步状态，也未验证进程是否完全退出。

**确认根因**: A5-RC-04
**证据**: 1）在生产集群A主机上，使用`ps aux`确认存在残留的`gaussdb`进程，其PPID为1（init进程接管），表明原进程被强制杀死后未清理干净。2）检查倒换脚本日志，发现`kill -9`命令执行后，脚本立即执行了下一步（启动容灾集群B接管），中间无等待和状态检查。3）CM日志中，在`kill`命令执行后，仍持续记录与这些残留进程的心跳尝试及超时，最终触发DN下线和集群无主。残留的DN进程导致集群状态混乱，进而影响了与容灾集群的正常复制关系建立。

### 修复措施

彻底停止原生产集群A，清理残留状态，然后重建主备复制关系。

**修复操作**:

- 在生产集群A所有节点上，使用`cm_ctl stop`命令强制停止整个集群（包括CM和所有DN残留进程）。
- 使用`ps aux | grep gaussdb`和`ipcs`命令检查并确保所有相关进程和共享内存段已被清理。
- 在容灾集群B上，执行`gs_ctl build -b full -D <备库数据目录> -h <原生产集群A主机IP>`，重新构建备库。
- 验证复制状态：在容灾集群B上查询`dbe_perf.replication_stat`，确认WAL sender进程正常，复制延迟逐渐减少至0。
- 修改容灾倒换脚本：在`kill`命令后，增加循环检查进程是否完全退出的逻辑，并优先使用`cm_ctl stop`或`gs_ctl stop`优雅停止数据库服务。
