# 主备切换后旧主未停导致脑裂，引发应用查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(node_standby)`
  - `recovery_min_apply_delay` = `0`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-01** → **OB-034**: 主备切换后，旧主节点因网络分区或进程hang未完全停止，仍以主库身份接受写入，导致新旧主库数据分叉，WAL日志序列不再一致，备库无法从任一主库持续同步，复制延迟持续增长。
- **OB-034** → **OB-004**: 应用通过读写分离中间件访问备库，由于主备复制延迟持续升高，备库数据严重滞后于主库，导致应用查询到的数据是过时的旧数据。当业务逻辑依赖最新数据时，应用层会因等待或重试而感知到查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个业务模块的查询接口响应时间从平均50ms飙升至5秒以上，大量请求超时，用户投诉无法看到最新的订单状态和库存信息。告警显示应用连接的是备库地址。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录备库，检查当前负载和复制状态。发现备库自身负载很低，但复制延迟巨大。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.session_stat WHERE query like '%SELECT%' ORDER BY duration desc limit 10;"
```

**关键发现**: `pg_stat_replication`视图显示，备库的`replay_lsn`远远落后于`sent_lsn`，`replay_lag`显示延迟超过1小时，并且`sent_lsn`在近一小时内没有增长。备库上运行的查询本身执行很快，但返回的数据确实是旧数据。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01 (网络带宽不足)、E1-RC-02 (备库I/O不足)、E1-RC-03 (大事务) 被排除，因为备库负载监控正常，网络无丢包，且主库近期无大事务告警。核心疑点是`sent_lsn`停滞，表明WAL发送端可能有问题。

### 根因确认 [T+20m]

DBA转而检查主库状态。通过集群管理工具发现存在两个节点都声称自己是主库，且监听端口都处于服务状态。进一步检查发现，旧主库在之前的计划内切换操作后，因`gs_ctl stop`命令未完全生效（进程部分hang住），仍保留了部分服务能力。

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ssh node_primary "gsql -d postgres -p 26000 -c 'SELECT pg_is_in_recovery();'"
```

```sql
ssh node_old_primary "gsql -d postgres -p 26000 -c 'SELECT pg_is_in_recovery();'"
```

```sql
ssh node_old_primary "ps aux | grep gaussdb"
```

```sql
ssh node_old_primary "netstat -tlnp | grep :26000"
```

**确认根因**: D1-RC-01
**证据**: 1. `cm_ctl query`显示集群认为`node_primary`是当前主库。2. 但直接连接`node_old_primary`的26000端口成功，且执行`pg_is_in_recovery()`返回`f`，表明它自认为也是主库。3. 在`node_old_primary`上，gaussdb进程仍在运行并监听端口。4. 对比两个“主库”的当前WAL写入位置（`pg_current_wal_lsn()`）和时间线（`pg_control_checkpoint()`中的`TimelineID`），发现两者不同且都在增长，确认发生了脑裂，数据已分叉。这正是备库`sent_lsn`停滞的原因——它连接的旧主库时间线已被新主库抛弃。

### 修复措施

立即强制停止旧主库进程，并以备份为基础重建备库，确保数据一致性。

**修复操作**:

- 在`node_old_primary`上使用`kill -9`强制终止残留的gaussdb进程。
- 清理`node_old_primary`上的数据目录，使用`gs_basebackup`从确认的新主库`node_primary`拉取全新全量备份进行重建。
- 修改运维流程，在切换后增加强制检查和进程确认步骤，确保旧主库服务端口完全关闭。
- 通知应用侧，在备库重建完成前，读写分离中间件暂时将读流量也指向主库。
