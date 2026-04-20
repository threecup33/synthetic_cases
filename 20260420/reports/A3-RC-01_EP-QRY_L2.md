# 网络抖动引发DN选主超时，导致集群无主及查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-01 — 网络抖动致选主超时 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `cmserver_heartbeat_timeout` = `10s`
  - `cmserver_demote_delay_time` = `10s`
  - `cmserver_connect_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-01 | RC | 网络抖动致选主超时 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-01** → **OB-039**: 集群节点间网络发生间歇性高延迟或丢包，导致CM（Cluster Manager）组件无法在规定时间内（如默认的10秒）收到其他DN（Data Node）的心跳响应，从而记录心跳超时事件。
- **OB-039** → **OB-045**: 由于多个DN心跳连续超时，CM无法准确判断当前主DN的状态，也无法在备DN中成功选举出新的主节点。选主流程因无法达成多数派共识而超时失败，导致整个数据分片（Shard）或主备组进入无主状态，所有读写操作均无法执行。
- **OB-045** → **OB-004**: 集群进入无主状态后，CN（Coordinator Node）无法将查询请求路由到可用的主DN执行。CN会持续重试或等待，导致应用端发起的查询请求长时间得不到响应或超时，宏观上表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务接口平均响应时间从正常的50ms飙升至5秒以上，大量请求超时。通过gsql连接CN执行简单查询（如 SELECT 1;）也出现明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，检查数据库活动状态。发现大量活跃会话状态为‘idle in transaction’或‘active’，但执行时间远超正常。怀疑是锁竞争或慢查询导致。进一步检查集群整体状态。

**观察到的现象**: OB-045

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY xact_duration DESC LIMIT 10;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query
```

**关键发现**: cm_ctl query 命令显示，集群中一个数据分片（例如 group0）的状态为“Unavailable”，其主备角色信息显示为“Unknown”。cm_ctl query -Cvid 显示该分片的多个DN实例状态异常。

**考虑的假设**: B2-RC-01, B3-RC-01, A1-RC-01
**排除的假设**: B2-RC-01/B3-RC-01：检查pg_stat_activity和pg_locks，未发现大量锁等待或长时间持有锁的事务。, A1-RC-01：检查其他数据分片状态正常，且OS监控显示节点CPU、内存、磁盘IO均无异常，排除单DN资源过载导致多数派故障。

### 根因确认 [T+15m]

聚焦于状态异常的数据分片。登录CM主节点，查看CM日志（/var/log/gaussdb/cm/cm_agent-*.log 和 cm_server-*.log），寻找DN状态变化的根本原因。

**确认根因**: A3-RC-01
**证据**: 在CM Server日志中发现关键条目：`[CM_SERVER]WARNING: Heartbeat from DN instance 600X@'NodeIP' is timeout for consecutive 3 times.` 同时，在对应时间点的操作系统/var/log/messages中，发现网络接口有`kernel: eth0: NIC Link is Down`和`kernel: eth0: NIC Link is Up`的频繁记录，表明发生了网络链路抖动。CM因网络抖动无法在心跳超时时间内（cmserver_heartbeat_timeout）收到足够DN的响应，触发了选主流程，但选主过程中同样因网络问题，节点间投票通信超时，最终选主失败，集群进入无主状态。

### 修复措施

修复措施

**修复操作**:

- 1. 联系网络团队，排查并修复底层物理网络或虚拟交换机的不稳定问题。
- 2. 在确认网络恢复稳定后，通过CM手动触发一次主备切换或重启故障分片的DN实例，以恢复集群服务。命令示例：`cm_ctl switchover -n <node_id> -D <data_dir>` 或 `cm_ctl restart -n <node_id> -D <data_dir>`。
- 3. （可选）根据业务容忍度评估，适当调整CM心跳超时参数（如cmserver_heartbeat_timeout），但需权衡故障检测灵敏度与网络波动容忍度。
