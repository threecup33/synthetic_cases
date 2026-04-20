# 大事务致WAL激增触发备库拒接，集群选主失败进入不可用状态

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `500`
  - `wal_level` = `hot_standby`
  - `max_size_for_xlog_replay` = `128MB`
  - `enable_stream_replication` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个未提交的批量UPDATE大事务持续生成大量WAL日志，导致pg_xlog目录占用空间急剧增长。
- **OB-025** → **OB-034**: 主库WAL日志量巨大，通过网络传输到备库需要时间，同时备库回放大量WAL也需要时间，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-055**: 主库因磁盘满导致进程异常退出后，CM触发主备切换。但备库因复制延迟过高，其数据落后主库太多，超过了配置的max_size_for_xlog_replay（例如默认128MB），备库判断自身数据不完整，拒绝执行接管操作。
- **OB-055** → **OB-044**: 由于所有备DN均因复制延迟过高而拒绝接管，CM无法选出新的主DN，导致选主流程反复启动但始终无法完成。
- **OB-044** → **OB-041**: 选主流程无法完成，导致该分片（Shard）或节点组长时间处于无主状态，集群整体服务能力降级或完全不可用，CM上报集群不可用状态告警。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用`gsql -d postgres -c "SELECT local_role, peer_role, sync_state, sync_priority FROM pg_stat_get_stream_replications();"`查看主备同步状态，发现WAL sender进程状态正常。进一步使用`ifstat`或`sar -n DEV 1`监控主备节点间网卡流量，发现带宽利用率远未达到上限（例如仅30%）。同时，检查网络设备日志无丢包或错误记录。这些证据排除了网络带宽是导致复制延迟的根本原因。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产集群状态为“不可用”。通过CM管理界面查看，发现其中一个数据分片（DN组）状态异常，主DN显示为“Down”，备DN状态为“Standby”但未成功升主，集群整体服务降级，部分业务查询失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录CM管理节点，使用`cm_ctl query`查看集群详细状态。确认是DN组`group_1`的主节点`dn_6001`异常。登录故障主节点原主机，发现GaussDB进程已退出。检查`/gaussdb/data/dn_6001/pg_log/postgresql-*.log`，发现最后有大量`WARNING:  could not write block ... No space left on device`日志，随后进程终止。检查磁盘空间，发现`/gaussdb`分区使用率100%，其中`pg_xlog`目录异常巨大。同时，检查备节点`dn_6002`日志，发现大量`WARNING:  the gap between local LSN and remote LSN is too large`以及`FATAL:  cannot promote standby when the gap between local LSN and remote LSN exceeds max_size_for_xlog_replay`的日志。

**观察到的现象**: OB-024, OB-025, OB-034, OB-055

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/data/dn_6001/pg_xlog
```

```sql
tail -100 /gaussdb/data/dn_6001/pg_log/postgresql-*.log
```

```sql
tail -50 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

**关键发现**: 1. 主DN因磁盘满（WAL目录占满）而崩溃。2. 备DN因与主DN的LSN差距过大，拒绝接管。3. 主备复制延迟在故障前已非常高。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01：通过检查网络流量和WAL sender状态，排除了网络带宽不足的问题。

### 根因确认 [T+25m]

为了找出WAL激增和复制延迟的根本原因，DBA尝试从归档日志或幸存节点的活动会话历史中寻找线索。由于主DN已宕机，DBA登录另一个CN节点，查询全局活动视图历史。通过分析故障时间点前后的活跃会话，发现了一个长时间运行、未提交的事务。

**确认根因**: E1-RC-03
**证据**: DBA执行命令：`gsql -d postgres -c "SELECT * FROM dbe_perf.session_history WHERE start_time > now() - interval '2 hours' ORDER BY duration desc LIMIT 5;"`。查询结果显示，在故障发生前约1小时，有一个来自特定应用的连接开始执行一个`UPDATE large_table SET status = 'processed' WHERE create_time > '2023-01-01';`的语句，该语句影响预估数百万行，且该会话状态一直为`active`，直到主DN宕机。该大事务未提交，导致其产生的所有WAL日志都无法被回收或归档，持续堆积在`pg_xlog`目录，直至写满磁盘。

### 修复措施

1. 紧急清理磁盘空间：在主DN原节点，移动或删除部分非核心日志文件，腾出空间。2. 以单节点模式启动原主DN（使用`gs_ctl start -D /gaussdb/data/dn_6001 -M pending`），强制终止或回滚那个大事务。3. 清理WAL日志：事务回滚后，执行`checkpoint`，然后根据WAL归档情况清理过期的WAL文件。4. 重启原主DN并加入集群：关闭实例，使用`cm_ctl start -n dn_6001`由CM管理启动，使其作为备库重新同步。5. 优化应用：与开发团队沟通，将大批量更新操作改为分批提交，并设置合理的语句超时时间。6. 加强监控：增加对长事务、WAL目录大小、复制延迟的监控告警阈值。

**修复操作**:

- 清理磁盘空间
- 单节点模式启动并回滚大事务
- 执行checkpoint并清理WAL
- 通过CM重启节点加入集群
- 优化应用逻辑并加强监控
