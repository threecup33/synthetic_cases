# 业务高峰时段随机读负载激增导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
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
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-01** → **OB-028**: 大量并发查询产生随机I/O请求，导致磁盘队列深度增加，I/O等待时间（await）显著上升。
- **OB-028** → **OB-031**: 磁盘I/O等待时间（await）高企，直接表现为存储设备响应读写请求的延迟（读写延迟）急剧增加。
- **OB-031** → **OB-005**: 存储读写延迟高导致依赖磁盘I/O的查询（如全表扫描、索引扫描）执行缓慢，在pg_stat_activity中长时间处于‘active’状态，看起来无进展。
- **OB-005** → **OB-018**: 大量查询因等待I/O而长时间运行，导致pg_stat_activity中积压了大量状态为‘active’的会话。
- **OB-018** → **OB-004**: 大量活跃查询积压，系统整体处理能力下降，新提交的查询需要排队等待I/O资源，最终导致所有查询的响应时间（包括新查询和已积压的查询）普遍异常升高，引发用户投诉。

## 误导假设

### 假设 1: C4-RC-02 — checkpoint期间full_page_writes致I/O突发

- 支持该假设的 OB: OB-028, OB-031
- 排除证据: 通过查询`pg_stat_bgwriter`视图，发现`checkpoints_timed`和`checkpoints_req`在问题时段内并未显著增加，且`buffers_checkpoint`写入量平稳。同时，检查`postgresql.conf`确认`checkpoint_timeout`和`max_wal_size`配置正常，未触发频繁checkpoint。结合`iostat`观察，问题时段磁盘写吞吐（wkB/s）并未出现与checkpoint周期匹配的尖峰，因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控平台连续收到多个业务应用的数据库查询超时告警。DBA也接到用户投诉，称核心交易页面加载缓慢，部分查询超时失败。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先连接到主库，使用gsql检查当前活动会话和系统状态。
1. 查看活跃会话，发现大量查询处于‘active’状态且运行时间已超过正常值。
2. 检查操作系统资源，发现磁盘I/O等待指标异常高，但CPU使用率并未饱和。
3. 初步怀疑是checkpoint或后台进程导致的I/O突发。

**观察到的现象**: OB-018, OB-005, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat;"
```

```sql
iostat -x 1 5
```

**关键发现**: pg_stat_activity显示超过50个活跃查询，许多已运行超过30秒。iostat显示磁盘设备`/dev/sdb`的`await`指标持续在150ms以上，`%util`接近100%，但`w_await`（写等待）并不高。

**考虑的假设**: C4-RC-02
**排除的假设**: C4-RC-02：检查pg_stat_bgwriter和checkpoint配置后，未发现checkpoint频繁触发的证据。

### 根因确认 [T+25m]

排除checkpoint问题后，DBA深入分析I/O模式。通过检查正在执行的查询类型和数据库内部统计，定位到问题根源。
1. 分析长时间运行查询的执行计划，发现多个并发查询都在对几个大表进行全表扫描或非聚集索引扫描。
2. 检查`dbe_perf.statement`历史视图，发现问题开始时间点，针对这些大表的查询并发度突然从平时的个位数激增至30+。
3. 这些查询缺乏有效的过滤条件或索引，导致需要从磁盘随机读取大量数据页。结合`iostat`显示的`r_await`（读等待）极高而`w_await`正常，确认是随机读负载突增。

**确认根因**: C4-RC-01
**证据**: 1. `iostat`数据显示磁盘`r_await`持续超过200ms，`rkB/s`（每秒读千字节数）处于高位，表明随机读压力巨大。2. `pg_stat_activity`与`dbe_perf.statement`关联分析，确认激增的并发查询均涉及对大表的全表或低效索引扫描，其物理读（`dbe_perf.statement`中的`physical_reads`）指标异常高。3. 查询的业务方确认，在10:00启动了一个新的批量数据核对任务，该任务并发查询了多个历史大表。

### 修复措施

采取临时限流和长期优化结合的措施。

**修复操作**:

- 1. 紧急联系业务方，暂停引发高并发扫描的批量核对任务。
- 2. 对相关大表添加缺失的复合索引，优化查询条件。
- 3. 在应用层对类似批量查询任务增加并发度控制和错峰执行策略。
- 4. 建议业务改造，将全量核对改为增量核对，减少单次扫描数据量。
