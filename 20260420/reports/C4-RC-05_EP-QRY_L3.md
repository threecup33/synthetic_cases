# 存储介质性能退化导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）性能退化，导致底层物理读写延迟（如平均响应时间、尾部延迟）显著增加，数据库进程感知到的I/O操作耗时变长。
- **OB-031** → **OB-028**: 底层存储读写延迟增加，直接导致操作系统层面监控到的磁盘I/O等待时间（await）持续处于高位，I/O子系统成为瓶颈。
- **OB-028** → **OB-002**: 高I/O等待导致依赖磁盘的数据库操作（如排序、Hash连接）速度变慢，原本可在内存中完成的work_mem内排序因等待I/O而超时，被迫生成更多临时文件（temp files）到磁盘，进一步加剧I/O压力。
- **OB-002** → **OB-005**: 大量查询因等待磁盘排序/Hash溢出产生的临时文件I/O而阻塞，在pg_stat_activity中表现为长时间处于‘active’状态但无实际进展。
- **OB-005** → **OB-004**: 大量查询语句长时间运行无进展，导致应用端感知到的整体查询响应时间（P99/P95）异常升高，触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-031
- 排除证据: DBA通过查询dbe_perf.statement_history和pg_stat_statements，发现近期并未上线新业务或变更查询模式，典型查询的扫描行数和返回行数稳定。同时，检查pg_stat_user_tables的seq_scan和idx_scan速率，未发现随机读（索引扫描）负载有突发性增长。结合操作系统iostat监控，发现即使在业务低峰期，磁盘的await指标依然持续偏高，排除了业务负载突增导致I/O高的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口P99响应时间从平时的200ms内飙升至5秒以上，大量请求超时。用户开始投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先登录主库，使用gsql连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005, OB-028, OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, state, query, now() - xact_start AS xact_duration, now() - query_start AS query_duration FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan, idx_tup_fetch, n_tup_ins, n_tup_upd, n_tup_del FROM pg_stat_user_tables ORDER BY seq_tup_read + idx_tup_fetch DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示大量查询处于‘active’状态，且query_duration已超过数分钟，但查询本身并不复杂（OB-005）。2. 表扫描频率与历史基线相比无显著变化。3. 操作系统CPU使用率正常（~40%），但iostat显示数据盘（/dev/sdb）的await指标持续在150ms以上，远高于正常的5-10ms（OB-028, OB-031）。

**考虑的假设**: C4-RC-01, C4-RC-05
**排除的假设**: C4-RC-01 (通过业务负载分析和iostat在低峰期的持续高await排除)

### 根因确认 [T+45m]

排除了业务负载原因后，DBA深入分析I/O瓶颈的根源。检查数据库内部与I/O相关的统计信息，并尝试联系基础设施团队获取存储硬件状态。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = 'myappdb';"
```

```sql
gsql -d postgres -c "SELECT query, temp_blks_written FROM dbe_perf.statement_history WHERE dbname='myappdb' AND temp_blks_written > 0 ORDER BY temp_blks_written DESC LIMIT 10;"
```

```sql
smartctl -a /dev/sdb
```

```sql
cat /var/log/messages | grep -i sdb | tail -50
```

**确认根因**: C4-RC-05
**证据**: 1. 查询发现数据库的temp_files和temp_bytes在最近24小时激增（OB-002），大量原本设计在内存中完成的排序操作被迫写盘。2. 结合之前观察到的持续高await，怀疑磁盘本身性能问题。3. 执行smartctl检查，发现SSD（/dev/sdb）的‘Media_Wearout_Indicator’已降至10%，‘Reallocated_Sector_Ct’和‘Program_Fail_Count’等关键健康指标严重超标。操作系统日志中也出现相关磁盘‘I/O error’和‘retrying’的警告。这确认了存储硬件（SSD）已严重性能退化，是导致所有I/O相关问题的根本原因。

### 修复措施

与基础设施团队协作，制定存储硬件更换方案。在业务低峰期进行主备切换，将业务流量切至备库。然后下线原主库，更换故障SSD，使用gs_basebackup从新主库重建数据目录，并将其作为新备库加入集群。

**修复操作**:

- 1. 使用cm_ctl切换主备角色：`cm_ctl switchover -n <standby_node_name>`。
- 2. 业务验证在新主库上运行正常后，下线原故障主库节点。
- 3. 更换物理服务器上的故障SSD硬盘。
- 4. 在新硬盘上初始化数据目录，使用gs_basebackup从新主库拉取全量数据：`gs_basebackup -D /new/data/path -h <new_primary_ip> -p <port> -U replication`。
- 5. 修改新节点的postgresql.conf和pg_hba.conf，启动GaussDB进程，并通过cm_ctl将其添加为备库。
- 6. 监控新备库复制状态直至同步。
- 7. 制定计划，对集群中其他同批次SSD进行预防性检查和更换。
