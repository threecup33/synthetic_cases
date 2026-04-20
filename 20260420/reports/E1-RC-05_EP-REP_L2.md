# 逻辑复制冲突导致备库回放停滞与主库WAL积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_level` = `logical`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 逻辑复制槽用于跟踪备库已接收但未应用的WAL位置。当备库回放进程因数据冲突（如主备对同一行执行了不兼容的DML）而暂停时，备库无法向主库发送新的确认，导致主库上对应逻辑复制槽的`confirmed_flush`位置停滞不前，而主库持续产生新的WAL，使得槽位积压的WAL量持续增长。
- **OB-038** → **OB-025**: 在GaussDB/openGauss的逻辑复制或流复制场景下，主库会为每个复制槽保留其未确认的WAL日志文件，直到备库确认应用。当逻辑复制槽积压（`OB-038`）时，主库的`pg_xlog`（或`pg_wal`）目录下对应的WAL文件无法被删除或回收，导致该目录占用的磁盘空间持续异常增长。
- **OB-025** → **OB-034**: 主备复制延迟的计算基于备库回放的LSN与主库最新WAL LSN的差距。当主库WAL目录因积压而异常增长时，虽然WAL发送进程可能仍在工作，但备库的回放进程因冲突而卡住，无法推进其`replay_lsn`。因此，主库的`sent_lsn`与备库`replay_lsn`之间的差值会持续增大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟（replication lag）持续升高，已超过设定的15分钟阈值，且延迟曲线无收敛迹象。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制连接状态和网络。使用gsql连接主库，查询`pg_stat_replication`视图，发现WAL发送进程状态为`streaming`，但`sent_lsn`与`flush_lsn`/`replay_lsn`的差距巨大且`replay_lsn`长时间未变化。同时检查主库`pg_xlog`目录，发现其大小异常。

**观察到的现象**: OB-034, OB-025, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 1. `pg_stat_replication`显示备库`replay_lsn`停滞在某个位置超过1小时，而`sent_lsn`持续增长。2. `pg_xlog`目录占用已超过200GB，远超正常范围。3. 存在一个逻辑复制槽，其`confirmed_flush_lsn`与当前`pg_current_wal_lsn()`差距巨大，且`active`为`t`。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01（网络带宽不足）：主备间网络监控显示带宽使用率正常，无丢包。, E1-RC-02（备库I/O不足）：登录备库检查`iostat`，磁盘util和await值均正常，且备库CPU/内存负载不高。, E1-RC-03（大事务致WAL突增）：查询主库近期无长时间运行的大事务，且WAL生成速率平稳，非突发模式。

### 根因确认 [T+30m]

聚焦于逻辑复制槽积压和备库回放停滞。登录备库，检查其日志（`pg_log`）和回放进程状态。在备库日志中发现持续报错，提示在应用某个WAL记录时发生冲突，违反了唯一约束。

**确认根因**: E1-RC-05
**证据**: 备库的`pg_log`中反复出现错误日志：`ERROR: duplicate key value violates unique constraint "pk_orders"`，并伴随`CONTEXT: logical replication table synchronization worker for subscription "sub_order", table "public.orders"`。这表明逻辑复制在同步`orders`表时，因主库插入了备库已存在的键值（可能因之前的手动数据修补未同步），导致回放进程被阻塞，无法继续应用后续WAL，进而造成主库复制槽积压和WAL目录膨胀，最终体现为复制延迟升高。

### 修复措施

解决逻辑复制冲突，恢复备库回放。

**修复操作**:

- 在备库上，暂停逻辑复制订阅：`gsql -d postgres -c "ALTER SUBSCRIPTION sub_order DISABLE;"`。
- 手动处理冲突数据：根据日志中的冲突键值，在备库上谨慎地删除或更新冲突行，确保与主库的最终一致。
- 在备库上重新启用订阅：`gsql -d postgres -c "ALTER SUBSCRIPTION sub_order ENABLE;"`。
- 观察备库`pg_log`，确认冲突错误消失，`replay_lsn`开始向前推进。
- 主库上观察到逻辑复制槽的`confirmed_flush_lsn`开始更新，`pg_xlog`目录空间逐渐被回收，复制延迟下降至正常水平。
