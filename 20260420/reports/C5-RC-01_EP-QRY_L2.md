# 逻辑备份占用带宽导致主备延迟高及业务查询响应慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 运维人员使用 gs_dump 进行全库逻辑备份，并通过网络将备份文件传输到远程存储，该操作持续产生大量网络流量，导致数据库节点间通信（主备同步、CN-DN通信）可用的网络带宽被严重挤占。
- **OB-032** → **OB-034**: 网络带宽饱和导致主库产生的 WAL 日志无法及时通过网络传输到备库，备库的 WAL receiver 进程接收数据变慢，导致备库 replay_lsn 与主库 sent_lsn 之间的差距持续拉大，主备复制延迟升高。
- **OB-034** → **OB-004**: 由于主备复制延迟高，配置了同步提交（synchronous_commit = on）的事务需要在主库上等待备库的确认回复，这个等待时间被计入事务的提交时间，导致涉及写操作的业务查询整体响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，显示核心交易系统的数据库查询响应时间（P99）从平时的50ms左右飙升至2秒以上，大量前端请求超时，用户投诉激增。DBA通过监控大盘确认数据库服务未中断，但平均响应时间曲线出现陡增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用 gsql 连接数据库，检查当前活动会话和锁等待情况，试图定位慢查询或阻塞源。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN dbe_perf.session_history s ON l.pid = s.pid WHERE NOT granted;"
```

**关键发现**: 未发现明显的锁等待（OB-010）或大量活跃慢查询（OB-005）。活动会话中大部分是正常的业务SQL，执行时间略长但未达到秒级。

**考虑的假设**: B1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查相关表的索引存在且使用正常，执行计划未突变（OB-003）。, B2-RC-01 (等待行锁)：未发现未授予的锁（locktype = 'tuple' 或 'relation'）。

### 排查过程 [T+15m]

DBA怀疑是集群内部状态问题，开始检查主备复制状态和系统资源。

**观察到的现象**: OB-034, OB-032

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sync_state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT local_role, db_state, sync_state FROM pg_stat_get_stream_replications();"
```

```sql
ssh db_primary "sar -n DEV 1 5"
```

```sql
ssh db_primary "cm_ctl query -Cv"
```

**关键发现**: 1. 主备复制状态显示，备库的 replay_location 明显落后于主库的 sent_location，且差距在持续增大（OB-034）。2. 主库网卡 eth0 的带宽使用率持续在95%以上（OB-032）。3. CM显示集群状态正常，无节点下线（排除OB-040）。

**考虑的假设**: C5-RC-02, E1-RC-03
**排除的假设**: C5-RC-02 (主备同步数据量突增)：检查近期业务并无大促或批量数据导入，WAL生成速率平稳。, E1-RC-03 (大事务致WAL日志量突增)：检查当前和近期事务，未发现长时间运行、产生大量WAL的事务（OB-013）。

### 根因确认 [T+25m]

DBA排查高带宽使用的具体进程，发现非数据库内部进程。结合运维排期，定位到问题根源。

**确认根因**: C5-RC-01
**证据**: 在数据库服务器上执行 `nethogs` 命令，发现一个 `gs_dump` 进程和一个 `scp` 进程持续占用大量网络发送流量。经与运维团队确认，当时正在执行一个定期的全库逻辑备份任务，使用 `gs_dump` 导出后立即通过 `scp` 传送到远程备份服务器。这两个进程合计占用了超过80%的出口带宽，导致主备同步和业务查询的网络包严重排队延迟。

### 修复措施

立即与业务方协调后，暂停了正在进行的备份任务。网络带宽使用率迅速下降，主备复制延迟在几分钟内恢复正常，业务查询响应时间也随之恢复到正常水平。

**修复操作**:

- 使用 `kill` 命令终止了占用高带宽的 `gs_dump` 和 `scp` 进程。
- 修改备份策略：将全量逻辑备份安排在业务低峰期进行，并考虑使用 `gs_basebackup` 进行物理备份以减少对网络带宽的持续压力，或配置网络 QoS 策略限制备份流量。
- 在监控系统中增加对服务器出口带宽使用率的告警阈值。
