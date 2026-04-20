# 数据归档任务引发主备网络拥塞，导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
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
  - `synchronous_commit` = `remote_apply`
  - `max_wal_senders` = `16`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 主库执行了大规模数据归档迁移任务，将历史数据从业务表迁移到归档表，产生了大量WAL日志。这些WAL日志需要通过流复制通道实时同步到备库，导致主备间网络流量激增，占用了大部分可用带宽。
- **OB-032** → **OB-034**: 网络带宽被WAL同步流量占满，导致备库接收WAL日志的速度变慢。备库的WAL receiver进程无法及时接收主库发送的WAL数据，导致备库的replay_lsn与主库的sent_lsn之间的差距持续拉大，复制延迟不断升高。
- **OB-034** → **OB-004**: 由于主备复制延迟持续升高，触发了主库的‘synchronous_commit = remote_apply’或类似高一致性级别的等待。主库上的事务提交需要等待备库应用完对应的WAL日志才能返回，导致所有涉及提交的查询响应时间显著增加，应用出现超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的数据库查询平均响应时间从平时的50ms飙升至5秒以上，大量前端请求超时。通过gsql连接到数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

初步排查，首先检查数据库负载和锁情况。使用gsql查询dbe_perf.session_stat视图，发现大量会话状态为‘active’，但并未发现明显的锁等待（OB-010）或执行计划突变（OB-003）。检查系统资源，发现主库CPU和内存使用率正常，但通过操作系统命令（如sar -n DEV 1）发现主备间网卡（eth1）的发送/接收带宽利用率持续在95%以上。

**观察到的现象**: OB-032

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE NOT granted;"
```

```sql
sar -n DEV 1 5
```

**关键发现**: 1. 大量活跃查询，但无锁等待。2. 主备间网络接口带宽使用率接近100%。

**考虑的假设**: C5-RC-01, C5-RC-02, C5-RC-03
**排除的假设**: C5-RC-01：未发现gs_basebackup或其他数据迁移工具进程在运行。, C5-RC-03：检查pg_stat_activity中正在运行的查询，未发现返回超大结果集的SELECT语句。

### 根因确认 [T+25m]

聚焦于主备同步问题。查询主备复制状态，发现备库的replay延迟非常大且仍在增长。进一步检查主库的WAL发送状态和近期产生的WAL量。发现从某个时间点开始，WAL生成速率异常高。通过查询pg_stat_archiver和检查后台进程，发现有一个定期的数据归档存储过程正在执行，该过程在一个事务内批量更新和删除了上千万条历史记录。

**确认根因**: C5-RC-02
**证据**: 1. 执行 `gsql -d postgres -c "SELECT pid, application_name, sent_location, write_location, flush_location, replay_location FROM pg_stat_replication;"`，显示 replay_location 严重落后于 sent_location，延迟达GB级别（OB-034）。2. 执行 `gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as wal_size_mb;"` 并与历史基线对比，发现WAL生成速率激增。3. 结合 `SELECT * FROM pg_stat_activity WHERE application_name = 'DataArchiveJob';` 确认了正在执行的大规模归档任务。该任务产生了海量WAL，导致主备同步流量挤占网络带宽。

### 修复措施

临时措施是暂停或终止正在运行的归档任务。长期措施是优化归档逻辑，将大事务拆分为小批次提交，并考虑在业务低峰期执行，或调整主备同步模式（如改为异步）并在任务完成后切回。同时，评估是否需要升级主备间网络带宽。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止数据归档任务会话。
- 监控网络带宽使用率和主备延迟，确认指标恢复正常。
- 与应用团队评审归档脚本，将其重写为分批提交（每批10000条）并设置批次间间隔。
- 将优化后的归档任务调度至每日凌晨2点执行，并临时将 `synchronous_commit` 调整为 `local`，任务完成后恢复为 `remote_apply`。
