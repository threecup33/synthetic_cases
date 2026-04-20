# 主库存储性能退化引发的连锁性能问题

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）性能退化，导致底层物理读写延迟（如响应时间、IOPS）显著增加，数据库进程感知到的I/O操作耗时变长。
- **OB-031** → **OB-004**: 存储读写延迟增加，导致所有依赖磁盘I/O的查询（如需要读取数据页、写入WAL日志）的执行时间变长，整体查询响应时间升高。
- **OB-004** → **OB-005**: 查询响应时间普遍升高，使得部分原本较快的查询也进入长时间运行状态，在监控中表现为大量语句长时间处于‘running’状态且无进展。
- **OB-005** → **OB-012**: 大量长时间运行的语句可能持有锁（如行锁、表锁），其他等待这些锁的事务会因为锁持有者执行缓慢而长时间阻塞，最终超过lock_timeout设置。
- **OB-012** → **OB-028**: 大量事务因锁等待而长时间处于活动状态，这些事务本身可能也在执行I/O操作（如读取数据），叠加了系统整体的I/O负载，导致操作系统层面观测到的磁盘I/O等待队列变长，await指标持续高位。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-004, OB-005, OB-028
- 排除证据: 通过查询 dbe_perf.statement_history 和 pg_stat_statements，发现近期SQL模式、并发度和访问的数据量（扫描行数）与历史基线相比无明显变化。同时，检查 pg_stat_database 发现 blks_read 速率稳定，并未出现突发性增长。这排除了应用层随机读负载突增的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警，显示数据库主节点（Primary）所在数据盘的await指标持续超过200ms（正常<20ms），iostat显示util接近100%。同时，业务侧反馈多个关键应用查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库内部状态，排除由数据库内部活动（如Checkpoint、Vacuum）或应用负载突变引起的I/O压力。

**观察到的现象**: OB-004, OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state NOT LIKE 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_stat_all_tables ORDER BY n_dead_tup DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -c "SELECT datname, xact_commit, blks_read, blks_hit, tup_returned FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM pg_stat_statements ORDER BY total_time DESC LIMIT 20;"
```

**关键发现**: 1. pg_stat_activity显示大量查询处于‘active’状态，且执行时间远超平时（OB-005）。2. 发现部分事务因等待锁而阻塞，并触发了lock_timeout（OB-012）。3. pg_stat_statements显示Top SQL的执行总时间（total_time）和平均时间大幅上升（OB-004），但调用次数（calls）和扫描行数（rows）稳定。4. autovacuum和checkpoint活动频率正常，未发现异常激增。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-05
**排除的假设**: C4-RC-01：应用SQL模式和数据访问量稳定，无随机读负载突增证据。, C4-RC-02：checkpoint相关统计指标正常，未发现由checkpoint引发的I/O突发。

### 根因确认 [T+45m]

在排除数据库内部和应用层原因后，怀疑底层存储问题。进一步使用操作系统工具和硬件监控进行诊断。

**确认根因**: C4-RC-05
**证据**: 1. 使用 `fio` 工具对数据盘进行直接测试（随机读4k，队列深度32），测得平均延迟高达15ms，而历史基线为0.5ms，IOPS下降超过90%。2. 检查存储阵列/SSD的SMART信息（使用 `smartctl`），发现关键指标“Media_Wearout_Indicator”已降至10%以下，且“Reallocated_Sector_Ct”数值持续增长。3. 对比备库（Standby）磁盘的fio测试结果，其延迟正常（0.3ms）。结合主库上观测到的所有I/O相关性能指标劣化，最终确认为主库数据盘（SSD）因硬件老化导致性能严重退化。

### 修复措施

制定并执行修复方案，恢复数据库性能。

**修复操作**:

- 1. 立即与存储团队协调，申请更换故障SSD。
- 2. 在维护窗口，使用 cm_ctl switchover 执行主备切换，将业务流量切至原备库（此时已成为新主库）。
- 3. 对原主库（现备库）进行硬件更换。
- 4. 硬件更换后，使用 gs_ctl build -b full 从新主库重建备库，恢复主备高可用架构。
- 5. 复盘并建议将存储硬件健康度监控（如SMART指标）纳入数据库基础设施监控体系。
