# 高并发连接引发连锁反应，最终导致数据盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `checkpoint_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-10** → **OB-018**: 应用层连接池配置过大或连接泄漏，导致大量并发连接涌入数据库，每个连接执行查询，使得活跃会话数激增。
- **OB-018** → **OB-016**: 大量并发活跃查询同时执行，争抢CPU资源进行解析、优化、计算和I/O请求处理，导致系统CPU使用率持续处于高位。
- **OB-016** → **OB-028**: 高CPU使用率导致系统处理I/O请求的软中断和上下文切换开销增大，同时大量查询产生的物理I/O请求在存储队列中堆积，导致平均I/O等待时间（await）显著升高。
- **OB-028** → **OB-021**: 磁盘I/O延迟高导致checkpoint写入脏页的速度变慢，checkpoint进程需要更长时间才能完成，为了在checkpoint_timeout内完成检查点，系统被迫更频繁地启动checkpoint以处理持续产生的脏数据。
- **OB-021** → **OB-024**: checkpoint频率异常高，导致短时间内向数据文件写入大量脏页，同时频繁的checkpoint也意味着WAL日志的快速生成和切换，两者共同作用使得数据目录和pg_xlog目录的磁盘空间被快速消耗，使用率超过告警阈值。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-028
- 排除证据: 通过gsql连接数据库，使用`EXPLAIN (ANALYZE, BUFFERS)`分析几个典型慢查询，发现其执行计划均使用了合适的索引扫描（Index Scan或Index Only Scan），且`dbe_perf.statement`视图中未观察到全表扫描（Seq Scan）比例异常升高。同时检查相关表的索引定义完整，与业务查询条件匹配。因此排除缺少索引导致全表扫描进而引发高I/O等待的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（Primary）`/data`分区磁盘使用率达到95%，超过90%的告警阈值。告警信息包含近24小时磁盘使用率快速上升的趋势图。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先使用`df -h`确认`/data`分区使用率确为95%。进入数据库数据目录`/data/gaussdb/data`，使用`du -sh * | sort -rh`发现`base`（数据文件）和`pg_xlog`（WAL日志）目录占用最大且增长迅速。随后连接数据库，检查近期数据库状态。

**观察到的现象**: OB-021, OB-027

**执行的命令**:

```sql
df -h /data
```

```sql
cd /data/gaussdb/data && du -sh * | sort -rh
```

```sql
gsql -d postgres -c "SELECT current_timestamp, pg_database_size('my_db');"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint FROM dbe_perf.stat_bgwriter;"
```

**关键发现**: `base`目录大小在24小时内增长约50GB，`pg_xlog`目录大小维持在较高水平。`pg_stat_bgwriter`显示`checkpoints_req`（请求的检查点）数量在过去1小时内异常增多，远超`checkpoints_timed`（定时检查点）。

**考虑的假设**: B1-RC-01, C4-RC-02
**排除的假设**: B1-RC-01 (排除原因见red_herrings)

### 排查过程 [T+45m]

怀疑是checkpoint异常导致磁盘写入暴增。检查系统资源状态和数据库内部活动。使用`top`和`iostat`观察实时状态，并查询数据库活跃会话。

**观察到的现象**: OB-016, OB-017, OB-018, OB-028

**执行的命令**:

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: 系统CPU使用率持续在95%以上，load average达到24（机器为16核）。磁盘`await`指标持续在150ms以上。数据库活跃会话数高达800+，远超平时水平（约100）。大量会话状态为`active`，执行着各种业务查询。

**考虑的假设**: B1-RC-10, C1-RC-02

### 根因确认 [T+60m]

将高活跃会话数与资源高消耗联系起来。进一步分析连接来源和会话状态，确认连接数异常的原因。

**确认根因**: B1-RC-10
**证据**: 1. 查询`SELECT application_name, client_addr, count(*) FROM pg_stat_activity GROUP BY 1,2 ORDER BY 3 DESC LIMIT 10;`发现大量连接来自少数几个应用服务器IP，且`application_name`相同，指向某个特定服务。2. 联系应用团队确认，该服务在约24小时前进行了重启，新的连接池配置参数`maxPoolSize`被误配为`1000`（原为100），且未设置合理的空闲超时。这导致该服务向数据库建立了远超预期的连接，并且这些连接持续活跃执行查询。3. 高并发查询压垮了CPU和I/O，进而触发了频繁的checkpoint，最终在短时间内写入了大量数据，耗尽了磁盘空间。

### 修复措施

采取紧急措施降低影响并修复根本问题。

**修复操作**:

- 1. 与应用团队协作，立即重启问题应用服务，使用正确的连接池配置（maxPoolSize=100, idleTimeout=5min）。
- 2. 在数据库端，使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = '问题应用名' AND pid <> pg_backend_pid();`清理部分历史异常连接（谨慎操作）。
- 3. 临时增加磁盘空间或清理旧备份/日志文件以缓解空间压力。
- 4. 建议在数据库层面设置`max_connections`的合理值，并配置连接数监控告警。
- 5. 复盘并规范应用配置的发布检查流程。
