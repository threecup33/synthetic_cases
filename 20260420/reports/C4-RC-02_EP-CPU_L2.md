# 主库周期性Checkpoint触发full_page_writes导致I/O风暴，引发CPU饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `checkpoint_timeout` = `5min`
  - `full_page_writes` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-02** → **OB-028**: checkpoint进程触发时，由于full_page_writes=on，需要将每个脏页的完整映像（包含首次修改后的数据）写入WAL日志，并在checkpoint期间将大量脏页刷盘，导致磁盘I/O请求量在短时间内急剧增加，磁盘队列深度和I/O等待时间（await）显著上升。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续高位，导致所有依赖磁盘I/O的查询（如需要读取数据页、写入WAL、执行排序/哈希等）的执行时间被拉长，因为进程在等待I/O完成时处于不可中断睡眠状态，查询的整体响应时间因此异常升高。
- **OB-004** → **OB-016**: 大量查询因等待I/O而执行时间变长，导致并发执行的查询在系统中积压。这些积压的查询在获得CPU时间片后，会快速消耗CPU进行计算（如解析、优化、执行计划运算、内存数据处理），但由于I/O瓶颈，整体处理吞吐量并未提升，CPU在等待队列有任务时持续处于高利用率状态，表现为CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。同时，业务侧反馈部分关键查询响应变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用gsql连接数据库，查看当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY backend_start DESC LIMIT 20;"
```

```sql
top -c -u gaussdb
```

```sql
iostat -x 1 5
```

**关键发现**: pg_stat_activity显示大量查询处于‘active’状态，但查询本身并不复杂。top命令显示gaussdb进程CPU占用率高，且wa（I/O等待）指标也异常高，达到30%以上。iostat显示数据盘（/dev/sdb）的await指标持续在100ms以上，远高于平时的5ms，且%util接近100%。

**考虑的假设**: C1-RC-01, C1-RC-02, C4-RC-01
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查pg_stat_statements和当前活动查询，未发现异常的全表扫描模式。, C1-RC-02（高并发短查询CPU争抢）：虽然连接数多，但查询响应时间普遍变慢，不符合短查询特征，且iostat显示I/O是主要瓶颈。, C4-RC-01（随机读负载突增）：检查数据库读写模式，业务负载稳定，未发现新的随机读密集型作业。观察iostat的rkB/s和wkB/s，发现写入带宽（wkB/s）在特定时间点有周期性尖峰。

### 根因确认 [T+20m]

怀疑I/O尖峰与数据库内部机制有关。检查数据库检查点、WAL写入等相关指标和配置。

**确认根因**: C4-RC-02
**证据**: 1. 查询检查点统计：`gsql -d postgres -c "SELECT * FROM dbe_perf.checkpoint;"` 显示checkpoint_write_time和checkpoint_sync_time在告警时段内显著增加。
2. 查询WAL生成速率：`gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_walfile_name(pg_current_wal_lsn());"` 结合历史监控，发现WAL切换频率在告警时段加快。
3. 检查关键参数：`gsql -d postgres -c "SHOW full_page_writes; SHOW checkpoint_timeout;"` 确认full_page_writes=on，checkpoint_timeout=5min。
4. 关联时间点：将iostat观测到的周期性I/O写入尖峰（间隔约5分钟）与checkpoint_timeout配置关联，时间点完全吻合。结论：周期性checkpoint触发，由于full_page_writes开启，导致大量完整页映像写入WAL并伴随脏页刷盘，引发突发性高I/O负载，进而导致I/O等待高、查询变慢和CPU因任务积压而饱和。

### 修复措施

调整检查点相关参数，平滑I/O写入，并评估关闭full_page_writes的风险。

**修复操作**:

- 短期缓解：通过gsql动态调整参数，增加checkpoint_timeout，减少checkpoint频率，并增加checkpoint_completion_target，使刷盘更平滑：`ALTER SYSTEM SET checkpoint_timeout TO '15min'; ALTER SYSTEM SET checkpoint_completion_target TO '0.9';` 然后执行`SELECT pg_reload_conf();`。
- 长期优化：评估在存储具有掉电保护（如电池备份缓存）或使用支持原子写的文件系统（如ZFS）时，将full_page_writes设置为off的可能性，以从根本上减少checkpoint期间的WAL写入量。在测试环境验证后，于业务低峰期变更。
- 监控加固：将磁盘await、checkpoint相关指标纳入核心监控，并设置告警阈值。
