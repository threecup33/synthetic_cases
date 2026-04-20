# 应用缓存失效引发连锁反应致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `2min`
  - `wal_sender_timeout` = `60s`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-04** → **OB-034**: 应用层缓存未失效，导致大量读请求绕过数据库直接命中缓存，数据库负载骤降，主库WAL发送线程（WAL sender）因无新WAL产生而进入空闲状态，备库回放进程（WAL receiver）持续等待新WAL，导致sent_lsn与replay_lsn差值持续增大，表现为复制延迟升高。
- **OB-034** → **OB-005**: 由于主备复制延迟持续升高，DBA或监控系统执行检查复制状态的查询（如查询pg_stat_replication），该查询需要获取系统视图的锁以读取一致性状态。此时，一个长时间运行的DDL操作（如ALTER TABLE）正在执行，持有了相关系统表的AccessExclusiveLock，阻塞了状态查询，导致查询语句长时间处于running状态。
- **OB-005** → **OB-010**: 长时间运行的DDL操作阻塞了多个并发执行的复制状态检查查询，这些查询在pg_stat_activity中显示为等待锁（wait_event_type为Lock）。
- **OB-010** → **OB-012**: 被阻塞的查询等待时间超过了数据库配置的lock_timeout（例如默认的2分钟），查询被强制取消，在pg_log中留下‘canceling statement due to lock timeout’的日志。
- **OB-012** → **OB-004**: 应用层缓存失效策略调整后，读请求重新涌入数据库。此时，之前被锁超时取消的监控查询、以及因锁等待而积压的其他业务查询同时执行，与正常业务查询产生资源争抢，导致整体查询响应时间（P99）异常升高，触发应用超时告警。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-034
- 排除证据: 通过cm_ctl query命令检查集群状态，确认集群中只有一个Primary节点，且所有Standby节点状态正常，未出现双主。同时，查询主备库关键业务表的数据校验和（使用gs_checksum工具或手动抽样对比），结果完全一致，排除了脑裂导致数据分叉进而引起复制延迟的可能性。pg_log中也未发现‘multiple primary nodes’或‘conflict with recovery’等脑裂相关日志。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易接口的数据库查询P99响应时间从平时的50ms飙升至5秒以上，大量请求超时。通过gsql连接到主库，执行`SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND application_name LIKE '%AppServer%' ORDER BY query_start;`，观察到大量活跃查询的执行时间已超过数秒。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是数据库内部性能问题。检查慢查询日志和当前活动会话。
1. 检查锁等待：`SELECT pg_blocking_pids(pid), * FROM dbe_perf.session_stat_activity WHERE wait_event_type = 'Lock';` 发现多个会话在等待同一个PID。
2. 定位阻塞源：`SELECT query FROM dbe_perf.session_stat_activity WHERE pid = <blocking_pid>;` 发现是一个长时间的`ALTER TABLE ... ADD COLUMN ...`操作。
3. 检查复制状态：`SELECT application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, write_lag, replay_lag FROM pg_stat_replication;` 发现两个备库的replay_lag均高达数小时。
4. 检查主库负载：`SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';` 发现除了那个DDL和几个被它阻塞的查询外，活跃连接数远低于平日高峰。

**观察到的现象**: OB-010, OB-034, OB-012

**执行的命令**:

```sql
SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND application_name LIKE '%AppServer%' ORDER BY query_start;
```

```sql
SELECT pg_blocking_pids(pid), * FROM dbe_perf.session_stat_activity WHERE wait_event_type = 'Lock';
```

```sql
SELECT query FROM dbe_perf.session_stat_activity WHERE pid = <blocking_pid>;
```

```sql
SELECT application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, write_lag, replay_lag FROM pg_stat_replication;
```

```sql
SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';
```

**关键发现**: 1. 存在一个长DDL阻塞了其他查询（OB-010）。2. 主备复制延迟极高（OB-034）。3. 主库当前活跃业务查询很少，与告警的流量不符。4. 在pg_log中发现稍早时间有‘canceling statement due to lock timeout’的日志（OB-012）。

**考虑的假设**: D1-RC-01, B3-RC-02
**排除的假设**: B3-RC-02 (DDL与DML争锁) 是直接现象，但不是根本原因。需要解释为何在业务低峰期执行高危DDL，以及为何复制延迟会这么高。

### 根因确认 [T+45m]

与运维和应用团队沟通。了解到在告警发生前约4小时，应用发布了新版本，错误地将某个核心查询结果的缓存失效时间从5分钟设置为24小时。这导致在发布后的几小时内，几乎所有读请求都命中了应用缓存，数据库负载骤降。DBA在监控上看到数据库‘很闲’，便安排执行了需要长时间持有AccessExclusiveLock的DDL操作。同时，由于主库几乎没有写负载，WAL生成极少，备库回放进程长时间等待，复制延迟不断累积（OB-034）。当缓存陆续过期（部分缓存设置为不同失效时间）或手动清理缓存后，读请求瞬间全部打回数据库，此时长DDL仍在执行，导致大量查询被阻塞（OB-005, OB-010）甚至超时（OB-012），进而引发整体响应时间飙升（OB-004）。

**确认根因**: D1-RC-04
**证据**: 1. 应用配置变更记录确认了缓存失效时间的误配置。2. 数据库监控历史图表显示，在DDL执行前约4小时至缓存失效前，主库的TPS和QPS降至平日的5%以下，与缓存生效时间段完全吻合。3. 备库的replay_lag增长曲线与主库负载下降的时间点吻合。

### 修复措施

1. 立即联系应用团队回滚缓存配置，将失效时间恢复为5分钟，并紧急重启应用服务以刷新缓存。2. 评估当前长DDL的进度，由于已执行大部分，决定让其继续完成，同时通知业务方相关表暂时不可写。3. 待DDL完成后，数据库负载和复制延迟逐渐恢复正常。4. 建立规范：禁止在仅凭短期监控判断数据库‘空闲’时执行高危操作，需结合业务周期和变更信息综合评估。

**修复操作**:

- 回滚应用缓存配置并重启服务
- 监控DDL完成情况
- 优化运维操作审批流程
