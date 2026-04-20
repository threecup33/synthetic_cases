# 高并发报表查询引发内存交换，导致数据库磁盘I/O等待飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 多个并发查询同时执行Hash Join操作，每个操作根据其work_mem配置申请大量内存用于构建哈希表。当并发量高时，总内存需求迅速超过物理内存上限，导致操作系统开始将内存页交换（swap）到磁盘，引发swap使用率持续上升。
- **OB-020** → **OB-028**: 操作系统内存页频繁在物理内存和swap分区之间交换，产生了大量额外的磁盘I/O操作。这些I/O操作与数据库正常的读写I/O叠加，导致磁盘队列深度增加，I/O等待时间（await）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点所在服务器的磁盘I/O等待时间（await）持续超过100ms，远超正常基线（<10ms）。同时，业务侧反馈多个报表查询响应时间显著变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先登录数据库主节点，使用操作系统命令检查磁盘和内存状态。发现swap分区使用率正在快速上升，已超过50%。同时，使用gsql连接数据库，查询当前活跃会话和内存使用情况。

**观察到的现象**: OB-020, OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
free -h
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT sum(totalsize)/1024/1024 as total_mem_mb FROM dbe_perf.session_memory_detail;"
```

**关键发现**: iostat显示磁盘await指标持续在150ms左右。free命令显示swap使用量在几分钟内从1GB增长到8GB。数据库会话查询显示有超过30个活跃会话正在执行复杂的多表关联报表查询。session_memory_detail显示当前会话总内存使用已接近服务器物理内存总量（32GB）。

**考虑的假设**: C4-RC-01, C4-RC-02, C2-RC-05
**排除的假设**: C4-RC-01（随机读负载突增）：检查pg_stat_statements未发现新的或突增的高频点查询模式。, C4-RC-02（checkpoint期间I/O突发）：检查pg_stat_bgwriter，checkpoint写入频率和数量正常，且告警时间点与checkpoint周期不匹配。

### 根因确认 [T+15m]

进一步分析慢查询的执行计划，确认高内存消耗的来源。

**确认根因**: C2-RC-05
**证据**: 使用gsql对其中一个活跃慢查询执行EXPLAIN ANALYZE，发现其执行计划中包含多个Hash Join节点。查询dbe_perf.operator_history，确认大量并发会话在同一时间段内执行了包含Hash Join操作的复杂查询。结合之前观察到的swap使用率飙升，确认根因为大量并发Hash Join操作消耗的内存总量超过了物理内存，触发系统swap，进而导致磁盘I/O成为瓶颈，表现为高await。

### 修复措施

采取临时限流和长期优化措施。

**修复操作**:

- 临时措施：通过应用层或连接池限制并发执行复杂报表查询的会话数。
- 优化措施：1. 审查并优化相关报表SQL，在连接条件上创建合适的索引，引导优化器选择Nested Loop或Merge Join而非Hash Join。2. 评估并适当调低全局work_mem参数（如从64MB降至32MB），或使用ALTER ROLE为报表用户单独设置较低的work_mem。3. 考虑对报表查询进行错峰调度。
