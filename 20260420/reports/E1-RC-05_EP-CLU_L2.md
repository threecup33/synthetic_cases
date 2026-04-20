# 逻辑复制冲突阻塞回放致WAL目录满引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L1 (score=4) |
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
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 备库在应用逻辑复制槽的WAL日志时，遇到主库已删除但备库仍尝试访问的数据冲突，导致回放进程（apply worker）挂起，WAL日志无法被消费，逻辑复制槽的confirmed_flush_lsn停滞不前，与主库的current_lsn差距持续拉大，形成积压。
- **OB-038** → **OB-025**: 由于逻辑复制槽回放被阻塞，备库无法向主库发送新的confirmed_flush_lsn，主库的WAL发送器（wal sender）会持续保留未被确认的WAL日志文件。这些文件无法被pg_wal目录的自动清理机制（基于archive_status和replication slots）回收，导致pg_wal目录占用空间持续快速增长。
- **OB-025** → **OB-041**: 主库pg_wal目录所在的磁盘分区被持续增长的WAL日志文件占满，导致数据库进程无法写入新的WAL日志。任何需要产生WAL的DML/DDL操作（包括checkpoint）都会失败，数据库服务进程（gaussdb）因此进入不可用状态，集群管理器（CM）检测到主DN异常后，集群状态变为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产GaussDB集群状态为“不可用”。通过gs_ctl query命令查询集群状态，确认主备双节点均无法提供读写服务。应用端报告所有数据库连接均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录主库节点，尝试连接数据库失败。检查操作系统日志（/var/log/messages）发现磁盘空间满的报错。检查数据库日志（/gaussdb/data/db1/pg_log/postgresql-*.log），发现大量“PANIC: could not write to file "pg_wal/...": No space left on device”错误。使用df -h命令确认数据库数据目录所在磁盘使用率为100%。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
gs_ctl query -D /gaussdb/data/db1
```

```sql
tail -f /var/log/messages
```

```sql
grep -i 'PANIC\|FATAL' /gaussdb/data/db1/pg_log/postgresql-*.log | tail -20
```

```sql
df -h /gaussdb
```

**关键发现**: 主库因磁盘空间不足（pg_wal目录满）而PANIC，导致集群不可用。

**考虑的假设**: C3-RC-01, C3-RC-05, E1-RC-03
**排除的假设**: C3-RC-01（归档失败）：检查archive_command配置和归档目录，命令执行正常，近期归档成功。, C3-RC-05（日志无限增长）：检查pg_log目录大小正常。, E1-RC-03（大事务）：查询dbe_perf.stat_activity和历史WAL生成速率，未发现异常大的事务或突增的WAL量。

### 根因确认 [T+25m]

清理部分临时文件释放少量空间后，紧急启动主库。首先检查复制槽状态，发现逻辑复制槽回放延迟极大。进一步查询备库回放进程状态和错误日志，定位到具体的冲突事务。

**确认根因**: E1-RC-05
**证据**: 1. 在主库执行 `SELECT slot_name, plugin, slot_type, confirmed_flush_lsn, pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn) AS delay_bytes FROM pg_replication_slots;` 显示逻辑复制槽'demo_logical_slot'的confirmed_flush_lsn长时间未推进，延迟达数百GB。
2. 在备库执行 `SELECT pid, application_name, state, sync_state, replay_lag FROM pg_stat_replication;` 显示WAL接收正常，但回放进程状态异常。
3. 检查备库日志（/gaussdb/data/db1_standby/pg_log），发现错误："ERROR: duplicate key value violates unique constraint \"pk_orders\"" 和 "CONTEXT: logical replication apply worker for subscription \"demo_sub\", relation \"public.orders\""。这表明备库在应用INSERT操作时，遇到了主键冲突，因为主库后续执行了DELETE操作，但备库在应用时序上先收到了INSERT。此冲突导致apply worker进程停止，逻辑复制槽积压。

### 修复措施

处理逻辑复制冲突，恢复备库回放，清理积压的WAL日志。

**修复操作**:

- 在备库上，使用gsql连接后执行 `SELECT pg_replication_origin_advance('demo_logical_slot', :'target_lsn');` 跳过冲突的WAL位置（需谨慎评估数据一致性影响）。
- 或在备库订阅端表中手动修复冲突数据（插入缺失行或删除重复行），然后重启逻辑复制工作进程。
- 监控确认逻辑复制槽延迟下降，主库pg_wal目录空间被自动回收。
- 制定规范，避免在逻辑复制拓扑中进行可能导致冲突的循环操作或无序DML。
