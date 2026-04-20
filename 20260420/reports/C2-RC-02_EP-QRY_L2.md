# 高并发查询因work_mem配置过高触发OOM与Swap导致性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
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
  - `work_mem` = `256MB`
  - `max_connections` = `500`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem参数设置过高（如256MB），当大量并发查询（如复杂排序、Hash连接）同时执行时，每个查询都会尝试申请其配置的work_mem内存。并发数乘以work_mem值可能远超物理内存总量，导致操作系统内存耗尽，触发OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-020**: OOM Killer触发后，虽然终止了部分进程释放了部分内存，但系统内存压力依然巨大。操作系统为了维持运行，会将大量不活跃的内存页交换（swap）到磁盘，以腾出物理内存给活跃进程，导致swap使用率持续上升。
- **OB-020** → **OB-004**: 高swap使用率意味着大量数据访问需要从慢速的磁盘交换区读取，而非物理内存。这导致I/O等待急剧增加，即使是原本简单的查询，其执行时间也会因为内存页频繁换入换出而显著升高，表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，DBA收到应用监控告警，显示多个核心业务查询响应时间（P95）从平时的毫秒级飙升至数十秒，大量用户操作超时。通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库活动会话和资源使用情况。

**观察到的现象**: OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY used_memory DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
free -h
```

```sql
vmstat 2 5
```

**关键发现**: 1. `dbe_perf.session_stat`显示大量会话处于‘active’状态，执行包含`ORDER BY`和`GROUP BY`的复杂查询。2. `dbe_perf.session_memory_detail`显示多个会话的`used_memory`接近或超过200MB。3. `top`命令显示系统内存使用率接近100%，`free`命令确认可用内存几乎为0。4. `vmstat`显示`si`（swap in）和`so`（swap out）列数值持续很高。

**考虑的假设**: C4-RC-01, C1-RC-01
**排除的假设**: C4-RC-01（随机读负载突增）：检查`iostat -x 2`，发现磁盘`await`确实高，但`%util`并未饱和，且高`await`与高`si/so`同时出现，表明I/O瓶颈源于内存交换，而非纯业务随机读。, C1-RC-01（大量并发全表扫描）：检查`pg_stat_statements`（如果启用）或`dbe_perf.statement`视图，发现耗时查询多为带排序和聚合的分析型查询，并非简单的全表扫描，CPU使用率`top`显示并非持续90%以上。

### 根因确认 [T+15m]

深入检查操作系统日志和数据库内存配置，定位根本原因。

**确认根因**: C2-RC-02
**证据**: 1. 检查`/var/log/messages`，发现多条`Out of memory: Killed process`记录，被杀进程名为`gaussdb`，确认OB-019发生。2. 使用gsql查询数据库参数：`SHOW work_mem;`，返回值为`256MB`。3. 结合`dbe_perf.session_stat`估算，高峰时约50个并发复杂查询，每个若使用满配work_mem，理论峰值内存需求为50 * 256MB = 12.8GB，这还不包括shared_buffers(16GB)和操作系统及其他进程开销，远超服务器物理内存(32GB)。4. 查询`pg_stat_statements`或慢日志，确认响应时间恶化的查询均是需要大量内存进行排序或哈希操作的语句。

### 修复措施

临时降低work_mem参数，并优化应用查询模式。

**修复操作**:

- 使用gsql执行：`ALTER SYSTEM SET work_mem TO '16MB';`
- 执行：`SELECT pg_reload_conf();` 使参数生效（或在主备环境下滚动重启）。
- 建议应用开发对大数据量排序/分组查询进行分批处理或增加索引优化。
- 制定计划，在业务低峰期对数据库进行压力测试，以确定更合理的work_mem值（如8MB-32MB范围）。
