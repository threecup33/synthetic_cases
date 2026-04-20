# 由随机读负载激增引发的CPU iowait告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-01** → **OB-028**: 业务上线新的报表查询，该查询涉及大量随机索引扫描，导致存储设备I/O队列深度激增，磁盘await指标（平均I/O等待时间）从正常的个位数ms飙升至数百ms。
- **OB-028** → **OB-016**: 高I/O等待导致大量数据库进程（backend）被阻塞在I/O系统调用上，进程状态为‘IO’或‘D’。操作系统调度器将CPU时间片分配给这些等待I/O的进程，但由于它们大部分时间在等待磁盘响应，导致CPU处于‘iowait’状态，系统监控工具将iowait计入CPU使用率，从而显示CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，告警持续15分钟未恢复。通过gsql连接数据库，执行简单查询感觉响应变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

初步排查，排除CPU密集型计算任务。首先检查数据库活动会话和慢查询。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement WHERE query like '%report%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. 发现大量会话状态为‘active’，执行的是同一个新上线的复杂报表查询。2. top命令显示CPU使用率中‘%wa’（iowait）占比高达85%，用户态和内核态CPU使用率并不高。3. 查询`dbe_perf.statement`发现该报表查询平均执行时间从之前的2秒激增到30秒以上。

**考虑的假设**: C1-RC-01, C1-RC-05
**排除的假设**: C1-RC-01，C1-RC-05。因为top显示用户态CPU使用率低，且活动查询并非全表扫描或复杂聚合，而是索引扫描。

### 根因确认 [T+15m]

深入排查I/O子系统，确认根因在于磁盘I/O瓶颈。

**确认根因**: C4-RC-01
**证据**: 1. 使用iostat -x 1命令观察磁盘指标，发现数据盘（例如/dev/sdb）的‘await’指标持续在200ms以上，而‘%util’接近100%。‘r/s’（每秒读请求）和‘rkB/s’（每秒读数据量）显著高于基线水平。2. 结合`dbe_perf.statement`中查询的执行计划（通过EXPLAIN ANALYZE获取），确认该报表查询使用了多个索引进行随机读，每次查询需要从磁盘读取数千个分散的数据页。3. 对比业务变更记录，确认该报表查询于告警前半小时上线，查询频率为每分钟数次。证据链表明，高并发的随机读负载超出了存储设备的IOPS处理能力，导致高I/O等待，进而表现为CPU iowait高。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 1. 临时措施：与业务方沟通，暂时降低该报表的查询频率。
- 2. 优化措施：a. 审查报表查询SQL与执行计划，考虑通过调整索引或物化视图来减少随机I/O。b. 评估存储性能，考虑升级为更高IOPS的SSD或调整RAID策略。c. 在数据库层面，检查并适当调大`effective_io_concurrency`参数以匹配存储能力。
