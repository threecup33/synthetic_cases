# DN内存泄漏与配置过高叠加导致集群不可用及复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `256MB`
  - `max_process_memory` = `48GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-05** → **OB-022**: DN进程因代码缺陷或第三方扩展导致内存持续分配但未释放，进程的私有内存（非shared_buffers）持续增长，表现为进程的other内存使用率不断攀升。
- **A1-RC-06** → **OB-022**: 静态配置的shared_buffers和work_mem总和超过了物理内存，导致数据库启动后，系统可用内存长期处于紧张状态，加剧了内存压力。
- **OB-022** → **OB-019**: 进程内存持续泄漏，加上静态配置过高占用了大量内存，导致系统物理内存和交换空间耗尽，Linux内核的OOM Killer被触发以回收内存。
- **OB-019** → **OB-056**: OOM Killer选择并杀死了内存泄漏最严重的DN主进程，导致该DN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现该DN进程已不存在，连续多次心跳超时后，CM将其标记为下线状态。
- **OB-040** → **OB-041**: 在分布式部署中，该DN属于多数派。多数派DN下线导致集群无法满足多数派存活条件，CM判定集群进入不可用状态，停止对外服务。
- **OB-041** → **OB-035**: 集群进入不可用状态后，主DN上的WAL sender进程因集群状态异常而主动断开与备DN的连接。
- **OB-035** → **OB-034**: WAL sender进程断开导致主备复制链路中断，备库无法接收新的WAL日志，sent_lsn停止增长，而replay_lsn保持不变，复制延迟持续升高直至无限大。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-022, OB-019
- 排除证据: 通过查询 dbe_perf.session_memory 和 dbe_perf.session_memory_detail 视图，发现内存使用最高的会话并非在执行复杂查询，其 statement 字段为空或为简单 idle 状态，且其 memory_mbytes 在无业务负载时仍在缓慢增长，排除了突发业务负载导致内存突增的可能。

### 假设 2: A1-RC-02 — 网络分区致多数派DN失联

- 支持该假设的 OB: OB-040, OB-041
- 排除证据: 使用 cm_ctl query -Cvid 和 cm_ctl query -z 检查集群状态，发现故障DN所在节点的CM进程状态正常，且能与其他节点CM通信。通过 ping 和 traceroute 命令测试节点间网络，无丢包和延迟异常。同时，查看 /var/log/messages 和 CM日志（$GAUSSLOG/cm/cm_agent/），未发现网络接口错误或连接重置的日志，排除了网络分区问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：生产集群备库复制延迟持续升高，已超过30分钟。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录备库，使用 gsql 连接后查询复制状态。发现 sent_lsn 和 replay_lsn 差距巨大且不再变化。尝试在主库查询 pg_stat_replication，发现对应备库的WAL sender进程state为‘startup’，但未正常发送数据。

**观察到的现象**: OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

**关键发现**: 备库 replication slot 存在，但主库WAL sender进程状态异常，未正常推进 sent_lsn。

**考虑的假设**: A1-RC-02
**排除的假设**: A1-RC-02 (通过检查网络和CM状态排除)

### 排查过程 [T+15m]

检查主集群整体状态。使用 cm_ctl 命令发现集群状态为不可用（Unavailable）。进一步查询显示其中一个DN（dn_6001）状态为 Down。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query
```

```sql
cm_ctl query -Cvidpd
```

```sql
ssh node1 "ps aux | grep gaussdb | grep dn_6001"
```

**关键发现**: 集群状态为 Unavailable。DN进程 dn_6001 在节点1上不存在。CM日志显示该DN因心跳超时被下线。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-01 (通过分析会话内存排除), A1-RC-02 (进一步确认)

### 排查过程 [T+30m]

登录故障DN所在节点（node1），检查系统日志（/var/log/messages）。发现约在告警前1小时，有内核OOM Killer杀死 gaussdb 进程的记录。检查 GaussDB 日志（$GAUSSLOG/pg_log/dn_6001/），发现进程异常退出，无 core dump 生成。

**观察到的现象**: OB-019, OB-056

**执行的命令**:

```sql
ssh node1 "grep -i 'killed process.*gaussdb' /var/log/messages"
```

```sql
ssh node1 "tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log"
```

**关键发现**: 系统日志确认 gaussdb 进程被 OOM Killer 杀死。数据库日志显示进程退出前无严重错误，属于非正常终止。

### 根因确认 [T+50m]

分析节点历史监控数据。发现故障前数日，该DN进程的RES内存（通过`top`或`ps`观察）呈现缓慢但持续上升的趋势，即使在业务低峰期也不回落。同时，检查数据库参数，发现 shared_buffers 配置为32GB，work_mem 为256MB，而服务器物理内存为64GB。估算静态配置已占用大量内存，留给OS和其他动态申请的空间不足。结合进程内存缓慢泄漏，最终触发OOM。

**确认根因**: A1-RC-05, A1-RC-06
**证据**: 1. 进程内存泄漏：从监控平台导出故障DN进程过去72小时内存使用曲线，显示其私有内存（VSS-RSS中非shared_buffers部分）从15GB缓慢增长至28GB，呈现典型泄漏特征。2. 静态配置过高：shared_buffers(32GB) + 预估work_mem(并发100*256MB≈25GB) 已接近物理内存(64GB)，未给OS和进程泄漏留出足够缓冲。两者叠加导致内存耗尽。

### 修复措施

1. 紧急恢复：通过 cm_ctl start -n node1 -D /data/dn_6001 尝试重启故障DN。重启后集群状态恢复，复制延迟逐渐消除。2. 参数优化：临时将 work_mem 调整为 64MB，并降低 max_connections。3. 根本解决：安排版本升级（已知内存泄漏问题在后续版本修复），并在升级前增加监控告警，对进程私有内存设置阈值。

**修复操作**:

- cm_ctl start -n node1 -D /data/dn_6001
- gsql -d postgres -c "ALTER SYSTEM SET work_mem TO '64MB';", "SELECT pg_reload_conf();"
- 制定版本升级计划并实施
