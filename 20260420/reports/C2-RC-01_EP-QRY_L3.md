# shared_buffers配置过高挤占OS cache导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `8MB`
  - `maintenance_work_mem` = `64MB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-01** → **OB-023**: shared_buffers参数被静态配置为物理内存的80%，导致数据库启动后即占用大量共享内存，使得共享内存使用率持续处于高位。
- **OB-023** → **OB-020**: 高共享内存占用挤占了操作系统文件缓存（page cache）所需的内存空间。当业务查询需要读取不在shared_buffers中的数据页时，操作系统因page cache不足，无法提供缓存加速，转而频繁触发磁盘I/O，并因内存压力触发swap换页，导致swap使用率持续上升。
- **OB-020** → **OB-028**: swap换页操作本身是磁盘I/O密集型操作，同时，因page cache被挤占，大量原本可由缓存服务的磁盘读请求必须直接访问物理磁盘。这两者叠加导致磁盘I/O队列深度增加，平均等待时间（await）持续升高。
- **OB-028** → **OB-001**: 磁盘I/O等待时间高，使得执行计划中涉及全表扫描（Seq Scan）的查询，其数据读取阶段被严重拖慢。即使执行计划本身未变，其物理I/O成本也因高延迟而剧增。
- **OB-001** → **OB-004**: 大量依赖全表扫描的查询（包括部分索引扫描回表）因I/O延迟高而执行缓慢，整体查询响应时间异常升高，触发应用超时告警。

## 误导假设

### 假设 1: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过gsql连接数据库，查询`dbe_perf.session_memory`和`pg_stat_activity`视图，发现当前活跃会话的work_mem使用峰值远低于单个会话的work_mem配置上限（8MB），且所有会话的work_mem使用总和仅占系统总内存的很小一部分。同时，检查`pg_stat_statements`中慢查询的执行计划，并未发现大量需要超大work_mem的排序或哈希操作。因此，排除了work_mem配置问题导致内存不足的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务查询响应时间（P99）从平时的毫秒级飙升至数秒，部分查询触发应用侧超时。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先登录主库，检查数据库负载和等待事件。

**观察到的现象**: OB-018, OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
top -b -n 1 | head -20
```

```sql
free -h
```

```sql
iostat -x 1 5
```

**关键发现**: 1. `pg_stat_activity`显示有大量活跃查询，状态为'running'，但执行时间已远超平时。2. `dbe_perf.wait_events`显示'I/O'类等待事件占比最高。3. `top`命令显示数据库进程CPU使用率不高（约30%），但`free`命令显示系统可用内存极少，swap使用率高达25%且持续增长。4. `iostat`显示数据盘（`/dev/sdb`）的`await`指标持续在100ms以上，远高于正常值（<10ms）。

**考虑的假设**: C2-RC-02, C4-RC-01, C2-RC-01
**排除的假设**: C2-RC-02：通过检查会话内存使用排除了work_mem问题。C4-RC-01：磁盘I/O延迟高是现象，而非初始根因，需要寻找导致I/O高的上游原因。

### 根因确认 [T+45m]

DBA深入分析内存配置与I/O行为的关联。

**确认根因**: C2-RC-01
**证据**: 1. 检查数据库关键内存配置：`gsql -d postgres -c 'SHOW shared_buffers;'` 返回32GB。服务器物理内存总容量为40GB。shared_buffers配置占用了物理内存的80%。2. 检查操作系统内存分布：通过`cat /proc/meminfo`发现`Cached`字段值异常低（仅几百MB），而正常情况下应为GB级别，这表明操作系统文件缓存（page cache）被严重挤占。3. 关联分析：高shared_buffers静态占用了大部分内存，导致OS没有足够内存用于缓存数据文件。当查询需要读取未缓存在shared_buffers中的数据时（例如全表扫描访问不热的数据），产生大量物理磁盘读。同时，内存压力触发swap，进一步加剧I/O负载。4. 验证：查询`pg_stat_statements`，发现响应时间劣化最严重的查询，其执行计划均包含对中大表的全表扫描（Seq Scan）。

### 修复措施

动态调整shared_buffers参数，并规划长期优化。

**修复操作**:

- 评估业务峰值内存需求后，通过gsql在线修改参数（需重启生效）：`ALTER SYSTEM SET shared_buffers TO '16GB';`
- 在业务低峰期，使用`gs_ctl restart -D /gaussdb/data`重启数据库实例使参数生效。
- 重启后，持续监控`free`、`iostat`和查询响应时间，确认swap使用率降至0%，磁盘await恢复正常，查询性能恢复。
- 制定计划：后续对频繁进行全表扫描的大表考虑增加合适的索引，并建立定期检查表膨胀和索引有效性的机制。
