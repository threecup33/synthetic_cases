# 业务高峰期间大量并发点查询导致磁盘I/O瓶颈，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-01** → **OB-028**: 大量并发查询产生随机I/O请求，导致磁盘队列深度增加，平均服务时间（await）显著上升。
- **OB-028** → **OB-031**: 磁盘I/O等待时间（await）持续高位，直接表现为存储设备响应每个读写请求的延迟（读写延迟）急剧增加。
- **OB-031** → **OB-004**: 存储读写延迟的突增导致所有依赖磁盘I/O的查询（包括索引扫描、数据页读取）执行时间变长，整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心交易接口响应时间（P99）从平时的50ms飙升至超过2秒，大量请求超时，用户投诉激增。DBA通过gsql连接到主库，在dbe_perf.session_history中观察到大量活跃查询的执行时间远超历史基线。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先怀疑是锁竞争或慢查询导致。检查锁等待和活跃会话。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT wait_event_type, wait_event, count(*) FROM dbe_perf.session WHERE state='active' AND wait_event IS NOT NULL GROUP BY 1,2 ORDER BY 3 DESC;"
```

```sql
gsql -d postgres -c "SELECT query, state, duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 未发现明显的锁等待（wait_event_type非'Lock'），但大量活跃查询的等待事件为'DataFileRead'。最慢的几个查询都是简单的SELECT ... WHERE id = ? 点查询，理论上应走索引且很快。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01, B3-RC-01。排查未发现行锁或DDL锁等待，pg_locks视图无异常阻塞链，排除锁资源竞争导致Hang。

### 排查过程 [T+15m]

怀疑是存储性能问题。登录数据库服务器，使用iostat检查磁盘I/O指标。同时检查数据库内部I/O统计。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement_iostat_complex_runtime ORDER BY read_kbytes DESC LIMIT 5;"
```

**关键发现**: iostat显示数据盘（/dev/sdb）的await指标持续在150ms以上（正常<10ms），%util接近100%。dbe_perf.statement_iostat_complex_runtime显示多个点查询的物理读（read_kbytes）很高。这表明磁盘已成为瓶颈，且大量请求是随机读。

**考虑的假设**: C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-02。检查pg_stat_bgwriter，checkpoint频率正常，未在checkpoint期间。C4-RC-03。shared_buffers配置32GB，业务数据热集约20GB，缓存命中率（pg_stat_database）显示>99%，排除缓存过小导致大量物理读。

### 根因确认 [T+25m]

结合业务时间点（促销活动开始）和监控数据，定位根因。

**确认根因**: C4-RC-01
**证据**: 1. 时间关联：问题发生与业务高峰（大量用户并发访问）完全同步。2. 负载特征：pg_stat_statements显示，高延迟查询均为基于非连续主键ID的点查询（SELECT * FROM orders WHERE order_id = $1），这种查询模式产生大量随机I/O。3. 资源瓶颈：iostat显示磁盘await激增，队列深度高，但读写吞吐量（MB/s）并未达到磁盘极限，符合随机I/O负载特征（IOPS瓶颈）。4. 排除其他：缓存命中率高，无checkpoint，无锁竞争。结论是突发的、高并发的随机读负载超出了底层存储的IOPS处理能力，导致I/O延迟飙升。

### 修复措施

临时扩容与长期优化结合。

**修复操作**:

- 【短期缓解】联系运维团队，紧急对数据库服务器所在存储进行纵向扩容，提升IOPS性能。
- 【应用层限流】与开发团队协调，在应用层对非核心查询功能进行限流降级，降低数据库并发压力。
- 【长期优化】建议业务方：1) 对查询进行归并，减少单点查询次数；2) 评估使用读写分离，将部分点查询流量导向只读备库；3) 规划存储升级，使用更高IOPS的SSD盘。
