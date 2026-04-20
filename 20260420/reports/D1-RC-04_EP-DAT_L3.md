# 应用缓存失效风暴引发备库复制延迟及数据页校验告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `wal_sender_timeout` = `60s`
  - `hot_standby` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-04** → **OB-004**: 应用层缓存未失效，导致大量读请求绕过数据库直接命中缓存，但写请求仍需访问数据库。当缓存批量失效或应用重启后，大量读请求瞬间涌入数据库，造成数据库负载激增，查询响应时间升高。
- **OB-004** → **OB-010**: 大量突发的读请求与正常的写请求并发，导致对同一数据行的读写锁争抢加剧，频繁出现行锁等待。
- **OB-010** → **OB-012**: 锁等待的会话数量过多，部分会话等待锁的时间超过了数据库配置的 lock_timeout 参数（例如默认的 1 分钟），导致这些会话被强制中断，抛出锁超时错误。
- **OB-012** → **OB-034**: 主库上因锁超时被中断的事务会回滚，产生回滚WAL。同时，主库负载高、锁竞争激烈导致WAL生成和发送速率不稳定。备库在应用这些包含回滚信息的WAL以及处理不稳定的WAL流时，回放速度跟不上，复制延迟持续升高。
- **OB-034** → **OB-048**: 备库复制延迟高，导致主库上已提交的、修复了某些数据页静默损坏的写操作（如通过 UPDATE 覆盖了坏块）的WAL日志长时间未在备库应用。此时，备库上原有的损坏数据页被后台巡检或查询触发读取，checksum校验失败告警。主库上的正确数据因延迟而未能同步到备库覆盖错误。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-048
- 排除证据: 通过 cm_ctl query 和 gsql 连接检查集群状态，确认当前主备角色清晰、稳定，无多个节点同时宣称自己是主库的情况。查询 pg_stat_replication 和备库的 pg_last_xlog_replay_location()，确认复制链路正常，只是延迟高，而非中断或双主写入。检查操作系统和数据库日志，未发现异常切换或旧主进程残留的记录。数据页checksum错误仅在备库特定旧数据页上出现，并非广泛的新写入数据不一致，这与脑裂导致双向写入产生逻辑冲突的特征不符。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库（Standby）节点出现数据页checksum校验失败（OB-048）。告警信息包含具体的文件路径和块号。同时，Zabbix监控显示备库的复制延迟（replay lag）指标在近一小时内从几秒持续增长到超过30分钟。

**观察到的现象**: OB-048, OB-034

### 排查过程 [T+15m]

DBA登录备库，尝试读取报错的数据页以确认问题，查询确实失败并报checksum错误。检查主备复制状态，发现延迟极高。随即登录主库，检查系统负载和会话情况。

**观察到的现象**: OB-004, OB-010, OB-034

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -h standby_ip -p 5432 -c "SELECT pg_last_xlog_receive_location(), pg_last_xlog_replay_location();"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT relname, pg_relation_filepath(oid) FROM pg_class WHERE pg_relation_filepath(oid) LIKE '%{告警中的文件路径片段}%';"
```

**关键发现**: 1. 主库 pg_stat_replication 显示到备库的 state='streaming'，但 flush_lag 和 replay_lag 非常大。2. 主库 dbe_perf.session_stat_activity 中有大量活跃的 SELECT 查询，且大部分是针对同一个大表的简单查询，这些查询的开始时间非常集中。3. 同时观察到少量 UPDATE 该表的语句处于 'active' 状态。4. 根据文件路径定位到出错的表是一个核心业务表。

**考虑的假设**: D1-RC-01, D1-RC-04, E1-RC-03
**排除的假设**: D1-RC-01: 证据见 red_herrings。E1-RC-03 (大事务致WAL日志量突增): 检查主库未发现运行时间极长、产生大量WAL的事务，且WAL生成速率监控未显示突增峰值，可排除。

### 根因确认 [T+45m]

聚焦于主库突发的读请求风暴。与应用团队沟通后得知，在告警发生前约30分钟，他们重启了该业务线的应用服务器集群，导致本地缓存全部失效。重启后，所有读请求直接压向数据库。这个表的数据在应用层被广泛缓存。进一步分析，该表某些数据页在很久以前因底层存储静默损坏已存在隐患，但在主库上，后续的UPDATE操作已经写入了新的正确数据页覆盖了它们。然而，由于缓存失效风暴导致主库锁竞争激烈、事务回滚（锁超时），进而使得复制延迟飙升，备库迟迟未能应用那些修复数据页的UPDATE操作的WAL，从而触发了对旧有损坏数据页的checksum校验。

**确认根因**: D1-RC-04
**证据**: 1. 应用日志确认在 T-30m 进行了大规模重启。2. 数据库慢日志显示，在 T-30m 开始，对该表的 SELECT 查询耗时和数量激增。3. 主库锁超时日志（pg_log）在相同时段出现大量 'lock timeout' 记录。4. 备库上触发checksum错误的数据页的LSN（通过 page_header() 函数读取，需在修复后操作）远落后于当时主库的当前LSN，证实该页在备库未被更新。5. 主库上对应数据块的文件内容经 dd 工具读取并校验，checksum正确。

### 修复措施

1. 短期：在应用层采用阶梯式缓存预热策略，避免所有缓存同时失效。对备库报错的数据页，在主库上对对应行执行一次强制更新（如 UPDATE SET col=col WHERE ctid='(fileid, blockid)'），并确保主库负载平稳，加速WAL同步。待备库延迟消除后，错误数据页被覆盖。2. 长期：优化应用缓存失效策略，引入分布式缓存或使用数据库缓存相关特性。调整数据库参数，如适当增加 max_connections 和 work_mem 以应对突发读负载，优化查询。建立存储层定期巡检机制，提前发现静默损坏。

**修复操作**:

- 协调应用进行分批重启与缓存预热
- 主库执行针对性数据页修复更新
- 监控备库复制延迟直至归零并确认checksum告警清除
- review 数据库与应用配置
