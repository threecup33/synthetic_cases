# 应用缓存失效与长更新事务交织引发主备中断及数据页校验告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-DAT_L4` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `0`
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-04** → **OB-004**: 应用层缓存未失效，导致大量读请求绕过数据库直接返回旧数据，而数据库后台仍需处理应用层未缓存的少量写请求和读请求，这些请求因资源争抢而变慢。
- **B3-RC-04** → **OB-010**: 应用执行大批量更新（如UPDATE table SET col=val WHERE id>1000000），该事务长时间持有行锁和表锁。
- **OB-010** → **OB-012**: 其他需要访问同一张表的DML操作（如SELECT FOR UPDATE, UPDATE, DELETE）被该长事务阻塞，等待时间超过了数据库配置的lock_timeout（默认0，即无限等待）。
- **OB-012** → **OB-005**: 被阻塞的查询语句在pg_stat_activity中显示为‘active’状态，但长时间无进展，表现为语句hang。
- **OB-005** → **OB-034**: 备库回放进程需要等待主库上被长事务锁住的WAL记录提交后才能继续回放，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟升高。
- **OB-034** → **OB-035**: 主备复制延迟持续增大，网络波动或备库压力导致WAL sender进程与备库的walreceiver进程之间的连接超时断开。
- **OB-035** → **OB-048**: WAL sender断开后，主备复制链路中断。此时若主库发生异常重启或崩溃，部分已提交事务的WAL可能未完全发送到备库。主库重启后，由于应用层缓存未失效，继续向主库写入新数据，这些新数据基于可能未持久化到备库的旧数据页进行修改。当后续通过gs_checksum工具或内部机制校验主库数据页时，发现基于旧物理状态计算出的checksum与当前页内容不匹配，报出checksum错误。本质上，这是逻辑不一致（应用缓存+主备数据短暂分歧）在物理存储上的一个表现。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-048, OB-034, OB-035
- 排除证据: 通过cm_ctl query和gs_ctl query -D <data_dir>检查集群状态，确认当前只有一个Primary节点，且所有Standby节点状态正常，未发现双主现象。查询gs_global_config和dbe_perf.gs_comm_status视图，未发现节点间存在分区。告警日志（pg_log）中未出现‘multiple masters detected’或‘brain split’相关错误。

### 假设 2: D1-RC-02 — 读写分离路由错误读到高延迟备库

- 支持该假设的 OB: OB-004, OB-048
- 排除证据: 检查应用连接串和中间件（如HAProxy、业务自身路由逻辑）配置，确认读请求明确指向主库IP和端口。在出现慢查询时，立即在备库执行相同查询，发现备库要么返回结果很快（数据是旧的），要么因复制延迟根本查不到刚写入的数据，与主库慢查询现象不符。同时，checksum错误是在主库数据目录上检测到的，与备库路由无关。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主库数据目录周期性checksum巡检失败，报告OB-048（数据页checksum校验失败）。同时，业务侧反馈部分查询响应变慢（OB-004）。

**观察到的现象**: OB-048, OB-004

### 排查过程 [T+10m]

DBA登录主库，首先怀疑是硬件静默错误或主备数据不一致导致。检查集群状态，排除脑裂可能。检查主备复制状态，发现延迟很高且存在中断历史。同时，在数据库中发现了大量被阻塞的会话。

**观察到的现象**: OB-034, OB-035, OB-005, OB-010, OB-012

**执行的命令**:

```sql
gs_checksum -D /gaussdb/data/dn1 --enable
```

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
select pid, query, wait_event_type, wait_event, state from dbe_perf.session_statistics where wait_event like '%lock%' or state='active';
```

```sql
select * from pg_stat_replication;
```

```sql
select now() - pg_last_xact_replay_timestamp() as replay_lag from pg_stat_get_wal_receiver();
```

**关键发现**: 1. gs_checksum确认特定用户表的几个数据页checksum不一致。2. 集群状态一主两备，无脑裂。3. pg_stat_replication显示备库状态为‘async’，sent_lsn与replay_lsn差距巨大（OB-034），且最近有连接断开记录（OB-035）。4. session_statistics显示多个会话在等待‘transactionid’或‘relation’锁，状态为‘active’但已运行数小时（OB-005, OB-010, OB-012）。其中一个会话正在执行一个涉及数百万行的大批量UPDATE。

**考虑的假设**: D1-RC-01, D1-RC-02, B3-RC-04
**排除的假设**: D1-RC-01（无脑裂证据）, D1-RC-02（读路由指向主库）

### 根因确认 [T+45m]

深入分析锁信息和业务逻辑。与开发团队沟通后得知，为了应对高峰读流量，应用层对热点表引入了为期10分钟的本地缓存。同时，在缓存失效前，触发了一个批量数据修正任务。

**确认根因**: D1-RC-04, B3-RC-04
**证据**: 1. 应用日志显示，在checksum告警前，缓存服务因网络分区曾短暂不可用，恢复后未主动清除已过期的数据库缓存，导致大量读请求未命中数据库（解释了整体负载不高但个别请求慢）。2. 数据库日志和pg_stat_activity锁定了一个长时间运行（超过2小时）的UPDATE事务（B3-RC-04），该事务正是在缓存失效窗口内发起，锁住了关键表。3. 时间线重构：长事务阻塞了其他操作和WAL发送->导致备库延迟并断开->主库短暂重启（因运维操作）->重启后，应用缓存（持有旧数据视图）继续工作并向主库写入‘新’数据->这些写入基于逻辑上已‘过时’的物理页，最终被checksum检测为不一致。两个根因共同作用导致了数据页校验失败的表象。

### 修复措施

1. 紧急干预：在业务低峰期，使用gsql连接主库，查询pg_stat_activity找到阻塞源头，评估后决定终止（SELECT pg_terminate_backend(pid)）该长更新事务。2. 修复复制：重启备库的WAL接收进程，并观察复制延迟逐渐追平。3. 清除应用缓存：强制重启应用服务或调用缓存清理接口，使所有缓存失效。4. 长期优化：a) 应用侧修改批量更新逻辑，采用分批提交（如使用游标或limit子句）。b) 建立数据库重大变更（如长时间DDL/DML）与缓存失效的联动机制。c) 考虑调整数据库的lock_timeout为一个合理值，避免无限等待。d) 加强复制链路监控，设置更敏感的延迟告警。

**修复操作**:

- 终止阻塞的长事务
- 重启备库WAL接收进程
- 强制失效应用层缓存
- 优化批量更新逻辑与缓存失效策略
