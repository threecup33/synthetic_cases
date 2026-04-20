# 备DN磁盘I/O异常导致健康检查失败，引发集群无主及复制延迟假性升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_health_check` = `on`
  - `health_check_timeout` = `30s`
  - `replconninfo1` = `localhost=192.168.1.101 localport=26001 remotehost=192.168.1.102 remoteport=26001`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-05** → **OB-045**: 备DN因健康检查（如磁盘I/O、内存、进程状态）长期不通过，被集群管理器（CM）判定为不健康，无法参与或完成选主流程，导致整个DN实例组无法选出主节点，集群进入无主状态。
- **OB-045** → **OB-034**: 集群进入无主状态后，所有写入请求（DML）因没有可接受写入的主DN而失败或阻塞，但WAL发送进程可能仍在运行。由于没有新的WAL产生，备库的replay_lsn无法推进，而sent_lsn可能仍在缓慢增长（来自旧WAL），导致监控显示的复制延迟（sent_lsn - replay_lsn）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB集群中，DN组group1的主备复制延迟持续升高，已超过10分钟，且延迟值（sent_lsn - replay_lsn）仍在不断增大。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录其中一个CN节点，尝试连接出现延迟的DN组group1进行排查。首先检查复制状态和WAL发送/回放进度。

**观察到的现象**: OB-034, OB-045

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -h 192.168.1.102 -p 26001 -c "SELECT pg_current_xlog_location(), pg_last_xlog_replay_location();"
```

```sql
gsql -d postgres -h 192.168.1.101 -p 26001 -c "SELECT pg_current_xlog_location();"
```

```sql
cm_ctl query -Cvd
```

**关键发现**: 1. 在CN上查询WAL发送者，发现到备DN（192.168.1.102）的状态为‘streaming’，但sent_lsn与备库查询到的replay_lsn差值巨大且replay_lsn长时间未变。2. 在主DN（192.168.1.101）上查询当前WAL位置，发现其LSN也长时间未增长。3. 使用cm_ctl查询集群状态，发现DN组group1的状态显示为‘Unavailable’，详细状态为‘No primary’。

**考虑的假设**: E1-RC-01, E1-RC-02, A3-RC-02
**排除的假设**: E1-RC-01（网络带宽不足）：检查网络监控，带宽使用率正常，无丢包。, E1-RC-02（备库I/O能力不足）：备DN的磁盘使用率和IOPS监控显示正常，且当前无其他高负载。, A3-RC-02（备DN同步落后超阈值致接管被拒）：当前集群状态是‘无主’，而非备库拒绝接管一个已存在的主库，方向不符。

### 根因确认 [T+20m]

聚焦于集群‘无主’状态。检查集群管理器日志和备DN的系统日志，以查明为何无法选出主节点。

**确认根因**: A3-RC-05
**证据**: 1. 查看备DN（192.168.1.102）的GaussDB日志（$GAUSSLOG/pg_log/dn_6001），发现大量‘health check failed for disk I/O’警告，显示磁盘读操作响应时间持续超过健康检查阈值（500ms）。2. 查看CM代理日志（$GAUSSLOG/cm/cm_agent），确认该备DN因磁盘I/O健康检查连续失败，被标记为‘DOWN’。3. 由于该备DN是组内唯一备用节点，其健康检查不通过导致CM无法将其提升为主，而原主DN可能因故障已下线，最终导致整个DN组无有效候选主节点，进入无主状态。

### 修复措施

修复备DN的底层磁盘I/O问题，恢复其健康状态，使集群能够自动或手动完成选主。

**修复操作**:

- 联系基础设施团队，检查备DN（192.168.1.102）所在服务器的磁盘硬件和驱动，发现一个RAID控制器电池老化导致写缓存策略降级，引发读延迟飙升。
- 更换RAID控制器电池，恢复缓存策略。
- 监控备DN的磁盘I/O延迟恢复正常后，通过CM命令手动触发一次健康检查：`cm_ctl check -n 192.168.1.102`。
- 确认健康检查通过后，使用CM命令尝试重建DN组group1：`cm_ctl build -D /data/gaussdb/data/dn1`（指定原主DN数据目录）。CM将自动选择健康的节点（此时备DN已健康）作为新主启动。
- 验证集群状态恢复：`cm_ctl query -Cvd` 显示DN组group1状态为‘Normal’，主备复制延迟迅速降为0。
