# 容灾倒换后主备延迟持续升高，原因为旧主进程未完全停止

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-04 — 倒换时主集群未完全停止 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_6001)`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-04 | RC | 倒换时主集群未完全停止 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-04** → **OB-035**: 执行容灾倒换时，由于脚本逻辑缺陷或人工操作失误，未能完全停止主集群的GaussDB进程。残留的旧主进程（如gaussdb）继续运行，但其WAL sender进程因集群状态异常（如CM已将其标记为备库）而无法正常工作，导致与备集群的连接断开。
- **OB-035** → **OB-034**: WAL sender进程断开后，主集群（残留进程）无法向备集群发送新的WAL日志。备集群的WAL receiver进程持续等待新数据，导致备集群的replay_lsn与主集群的sent_lsn（或flush_lsn）之间的差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

DBA在完成一次计划内的容灾倒换操作（将业务从主集群A切换到备集群B）后约5分钟，监控系统触发告警，显示新主集群（原备集群B）的复制延迟（replication lag）持续升高，已超过10分钟。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录新主集群B，检查复制状态。发现WAL receiver进程状态正常，但接收到的WAL日志位置长时间未更新。怀疑原主集群A的WAL发送端异常。

**观察到的现象**: OB-035

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.global_replication_slots;"
```

```sql
ssh root@clusterA-node1 "ps aux | grep gaussdb"
```

```sql
ssh root@clusterA-node1 "cm_ctl query -Cvid"
```

**关键发现**: 1. 在新主集群B上查询pg_stat_replication，结果为空，表明没有活跃的WAL sender连接到本节点。2. 检查复制槽，发现状态为'active'但无活动进程。3. 通过SSH登录原主集群A节点，发现gaussdb进程仍在运行。4. 在原主集群A上执行cm_ctl query，显示集群状态异常，CM认为本节点应为备库，但gaussdb进程仍以主库模式运行。

**考虑的假设**: A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-01（容灾网络中断）：检查集群间网络（ping, telnet端口），连接正常，排除网络问题。, A5-RC-03（备集群数据未追齐）：倒换前已验证主备数据一致，且当前问题是延迟持续增长，而非固定延迟，排除数据未追齐。

### 根因确认 [T+25m]

进一步分析原主集群A的进程和日志，确认倒换操作未彻底停止其数据库服务。

**确认根因**: A5-RC-04
**证据**: 1. 检查原主集群A的pg_log，发现大量"FATAL: could not connect to the primary server: server closed the connection unexpectedly"及"invalid magic number 0 in log segment 0, offset 0"等错误，表明其WAL sender进程在尝试以备库身份连接新主时失败。2. 回顾倒换操作记录，发现执行倒换脚本后，仅使用了`cm_ctl stop`命令停止了集群管理服务，但未使用`gs_ctl stop -D /path/to/data`或`cm_ctl stop -m immediate`等命令彻底停止数据库实例进程。残留的gaussdb进程导致集群出现‘脑裂’前兆，WAL发送链路中断。

### 修复措施

彻底停止原主集群的数据库进程，并重新建立正确的复制关系。

**修复操作**:

- 在原主集群A节点上，使用`gs_ctl stop -D /gaussdb/data/dn -m immediate`强制停止残留的gaussdb进程。
- 确认原主集群A所有数据库相关进程（gaussdb, walsender等）均已退出。
- 在新主集群B上，必要时重启WAL receiver相关进程或重建复制槽。
- 修改容灾倒换操作手册，明确增加‘彻底停止源端数据库实例进程’的步骤，并使用`ps aux | grep gaussdb`进行二次校验。
