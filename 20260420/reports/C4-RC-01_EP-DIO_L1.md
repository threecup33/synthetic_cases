# 报表任务引发随机读风暴导致数据库I/O延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `checkpoint_timeout` = `15min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-01** → **OB-031**: 业务应用启动了一个新的报表生成任务，该任务并发执行大量基于非索引列的随机点查询，导致存储设备（如SSD）的随机读IOPS需求瞬间超出其稳态处理能力，引发读写延迟显著上升。
- **OB-031** → **OB-028**: 存储设备读写延迟的突增，直接导致操作系统层面监控到的磁盘I/O等待时间（await）指标持续处于高位，因为数据库进程（如backend进程）在发起I/O请求后，需要等待更长时间才能获得存储设备的响应。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）指标持续超过100ms，已超过20分钟，告警阈值为50ms。同时，业务侧反馈部分查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先登录主节点服务器，使用iostat命令确认了磁盘await指标确实持续高位。随后连接到数据库，检查当前活跃会话和系统负载。

**观察到的现象**: OB-018, OB-031

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state NOT LIKE 'idle%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM dbe_perf.stat_all_tables WHERE schemaname NOT IN ('pg_catalog', 'dbe_perf') ORDER BY seq_tup_read DESC LIMIT 10;"
```

**关键发现**: iostat显示磁盘util接近100%，await在120ms左右。数据库中发现大量状态为‘active’的会话，执行着结构相似但WHERE条件值不同的SELECT语句，目标表是同一张大型报表基础表。stat_all_tables视图显示该表的seq_scan（全表扫描）计数正常，但idx_scan（索引扫描）计数在过去几分钟内急剧上升。

**考虑的假设**: C4-RC-02, C4-RC-03, C4-RC-01
**排除的假设**: C4-RC-02：检查pg_stat_bgwriter和最近checkpoint时间，未发现异常密集的checkpoint活动。C4-RC-03：shared_buffers配置为32GB，结合pg_buffercache视图采样分析，目标表的热点数据缓存命中率较高，排除因shared_buffers过小导致大量物理读的可能。

### 根因确认 [T+20m]

DBA进一步分析问题SQL的执行计划，并与应用团队沟通，确认了突增负载的来源。

**确认根因**: C4-RC-01
**证据**: 1. 对一条典型活跃SQL执行`EXPLAIN (ANALYZE, BUFFERS) ...`，显示其使用了索引扫描，但`Buffers: shared hit=XX read=大量`表明产生了大量物理读（read）。2. 该索引并非高选择性聚集索引，导致大量随机IO。3. 与应用团队确认，在告警开始时间点，一个新的后台报表生成服务上线，该服务并发发起数十个线程，每个线程执行大量基于用户ID（散列分布）的点查询，这正是随机读负载的源头。4. 在负载突增期间，存储设备的监控显示随机读IOPS达到了平时峰值的3倍以上，触及性能瓶颈。

### 修复措施

临时限制并发报表任务，长期优化数据访问模式或升级存储。

**修复操作**:

- 1. 与应用团队协调，立即暂停或限流新上线的报表生成任务。
- 2. 建议应用侧将随机点查询改为批量查询，或调整任务调度，避免集中爆发。
- 3. 评估存储性能指标，如长期存在此类需求，考虑升级存储硬件（如更换更高IOPS的SSD）或使用读写分离将报表查询路由至备库。
