# 读写分离路由错误致备库回放checksum失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `data_replicate_buffer_size` = `16MB`
  - `wal_receiver_buffer_size` = `16MB`
  - `enable_data_replicate` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件或应用配置的路由策略存在缺陷，将本应路由到主库的读请求错误地分发给了备库。由于备库存在复制延迟，导致应用读取到的数据是过时的旧版本。
- **OB-034** → **OB-048**: 应用读取到备库的旧数据后，基于此旧数据执行了后续的更新操作（UPDATE/DELETE）。这些更新操作在主库上执行，修改了数据页。当主库的WAL日志同步到备库后，备库回放这些WAL日志时，会尝试修改对应数据页，但发现数据页的当前内容（旧版本）与WAL日志中记录的预期旧版本内容不匹配，导致checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

数据库监控系统触发告警，显示备库（Standby）的pg_log中出现大量数据页checksum校验失败的ERROR日志。告警内容为“invalid page in block %u of relation base/%u/%u”。同时，应用侧报告部分用户的交易数据出现短暂的不一致现象。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录备库，检查近期错误日志，确认checksum错误集中在某几个业务表上。初步怀疑是硬件静默错误或主备数据不一致。首先检查主备复制状态和延迟。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_current_xlog_location() - replay_location AS replay_lag FROM pg_stat_get_stream_replications();"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.global_replication_status;"
```

**关键发现**: 查询显示主备复制链路正常（state='streaming'），但replay_lag持续在数MB到数十MB之间波动，表明存在持续的复制延迟（OB-034）。检查主库负载，发现并无异常高并发写入。

**考虑的假设**: D2-RC-04, D1-RC-02
**排除的假设**: D2-RC-04（存储层静默错误）。排除原因：checksum错误只发生在特定表的特定数据页上，且与业务操作时间点强相关，并非随机分布。使用gs_check工具对磁盘进行初步检查也未发现硬件告警。

### 根因确认 [T+45m]

DBA将注意力转向应用逻辑和读写分离配置。与应用开发团队沟通后，发现为了分担主库读压力，应用配置了读写分离中间件。DBA在中间件管理界面检查路由日志，并对比了发生checksum错误时间点前后的数据库慢查询日志（pg_log）。

**确认根因**: D1-RC-02
**证据**: 1. 中间件路由日志显示，在发生错误的时间段，本应路由到主库执行的一些关键“先读后写”事务中的SELECT语句，被错误地路由到了备库。2. 对比主库的pg_log，发现这些SELECT语句在备库执行后，紧接着在主库上出现了对应数据行的UPDATE/DELETE操作。3. 分析备库回放失败的WAL日志内容，确认其“预期旧版本”的数据内容，正是之前被错误路由到备库的SELECT语句所读取到的旧数据版本。这三者形成了完整的证据链：错误路由读旧数据 -> 基于旧数据在主库更新 -> 备库回放时旧版本不匹配 -> checksum失败。

### 修复措施

修复读写分离路由策略，并临时处理备库错误。

**修复操作**:

- 1. 立即与开发团队协作，修改读写分离中间件的路由规则，确保涉及后续写操作的读请求（通常在一个事务内或具有业务逻辑关联）强制路由到主库。
- 2. 在中间件配置中，增加对备库复制延迟的监控，当延迟超过阈值（如5秒）时，自动将读流量切回主库。
- 3. 对于已经出现checksum错误的备库，在业务低峰期执行主备切换（gs_ctl switchover），让原备库作为新主库重建，然后使用gs_basebackup从新主库重建原主库（新备库），以消除不一致的数据页。
- 4. 在应用代码层面，对关键业务逻辑的“读-改-写”操作加锁或使用SELECT ... FOR UPDATE，强制从主库读取最新数据。
