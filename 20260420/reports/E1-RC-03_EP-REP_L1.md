# 大事务更新导致WAL激增与主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_wal_size` = `64GB`
  - `synchronous_commit` = `on`
  - `replication_type` = `sync`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 应用执行了一个包含数百万行数据更新的大事务，该事务在提交前生成的所有WAL日志都必须保留在pg_xlog目录中，导致WAL日志文件在短时间内急剧膨胀。
- **OB-025** → **OB-034**: 主库WAL日志量激增，WAL sender进程需要发送的WAL数据量远超备库replay进程的处理能力，网络传输和备库I/O回放均出现瓶颈，导致备库replay_lsn持续落后于主库sent_lsn，复制延迟不断增大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库复制延迟持续升高，已超过10分钟，且延迟值仍在不断增大。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录主库，首先检查复制状态和网络状况。使用gsql连接主库，查询复制流状态。同时检查备库replay进程状态和I/O负载。

**观察到的现象**: OB-025, OB-013

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_xlogdir_size('pg_xlog'));"
```

```sql
gsql -d postgres -c "SELECT datname, pid, state, query, xact_start, query_start FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start;"
```

```sql
ssh standby_node "df -h /gaussdb/data"
```

```sql
ssh standby_node "iostat -x 1 5"
```

**关键发现**: 1. 主库pg_stat_replication显示sent_lsn与备库replay_lsn差距巨大且持续拉大。2. 主库pg_xlog目录大小已超过50GB，远超正常范围（通常几GB）。3. 主库活动会话中发现一个运行时间超过15分钟的事务，其SQL为一条大规模UPDATE语句。4. 备库磁盘I/O使用率正常，网络无丢包。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01: 网络带宽不足。通过检查网络监控和备库iostat，未发现网络带宽瓶颈或高丢包率。, E1-RC-02: 备库I/O能力不足。备库磁盘I/O await和%util均在正常范围内，排除备库I/O瓶颈。

### 根因确认 [T+20m]

结合WAL目录异常增长和长事务现象，深入分析该事务产生的WAL量。通过查询事务开始后的WAL生成位置变化来确认。

**确认根因**: E1-RC-03
**证据**: 1. 执行 `SELECT pg_current_xlog_location();` 记录当前LSN，与15分钟前监控记录的LSN对比，计算出WAL生成速率异常高（约300MB/分钟）。2. 该长事务（UPDATE large_table SET column = value WHERE condition）涉及超过500万行数据，在单事务内产生海量WAL日志。3. 由于事务未提交，其产生的WAL不能被清理或发送完毕，阻塞了正常的WAL流转，直接导致主库WAL堆积（OB-025）和备库复制延迟（OB-034）。

### 修复措施

与开发团队确认后，决定终止该大事务，并建议业务方将大批量操作改为分批提交。同时，临时增加主库磁盘空间以防WAL写满。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止执行大事务的会话。
- 事务终止后，观察到主库WAL sender开始快速发送积压的WAL，备库replay进程开始追赶。
- 建议应用侧将大规模更新修改为基于主键ID范围分批执行，每批提交一次。
- 在业务低峰期，检查并调整 `max_wal_size` 参数，为可能的大操作提供缓冲。
