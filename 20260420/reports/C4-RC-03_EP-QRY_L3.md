# GaussDB主备集群因shared_buffers配置过小导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-003 | OB | 执行计划发生突变 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-03** → **OB-003**: shared_buffers过小，导致数据库无法缓存足够的热数据页，优化器基于成本估算时，认为从内存读取的成本（shared_buffers_hit）远高于从磁盘读取的成本（seq_page_cost），从而更倾向于选择全表扫描而非索引扫描，导致执行计划发生突变。
- **OB-003** → **OB-001**: 执行计划从高效的索引扫描（Index Scan）或索引唯一扫描（Index Only Scan）突变为全表扫描（Seq Scan），导致需要读取的数据量急剧增加。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘顺序读取大量数据块，由于shared_buffers缓存命中率低，大量物理I/O请求涌入存储子系统，导致磁盘I/O队列深度增加，平均等待时间（await）持续升高。
- **OB-028** → **OB-031**: 磁盘I/O等待率高，意味着每个I/O请求在存储设备队列中等待服务的时间变长，直接表现为从操作系统层面观测到的存储读写延迟（如iostat的await、svctm）显著增加。
- **OB-031** → **OB-004**: 查询执行过程中，大量时间消耗在等待磁盘I/O响应上，CPU空闲等待I/O，导致单个查询的响应时间（RT）异常升高，应用端出现超时或用户感知卡顿。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-031
- 排除证据: 通过分析 `dbe_perf.statement` 视图，发现响应时间变慢的SQL执行计划均为全表扫描（Seq Scan），其I/O模式为顺序读，而非随机读。同时，使用 `iostat -x 1` 观察磁盘设备，发现 `%util` 和 `await` 虽高，但 `r/s`（每秒读请求数）并未出现与业务高峰无关的异常突增，且 `avgrq-sz`（平均请求扇区数）较大，符合顺序读特征，排除了由随机读负载突增（如大量索引点查并发）导致I/O延迟的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口响应时间（P99）从平时的50ms左右飙升至2秒以上，部分前端页面出现超时。通过gsql连接到主库，执行 `SELECT * FROM dbe_perf.session_wait_statistics WHERE wait_status='active' ORDER BY total_wait_time DESC LIMIT 10;`，发现大量会话的等待事件为 `DataFileRead`。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是存储I/O问题。使用 `iostat -x 1` 观察数据库数据盘，发现 `await` 持续在50ms以上（正常<5ms），`%util` 接近100%。同时，检查 `dbe_perf.statement` 视图，定位到具体变慢的SQL语句。使用 `EXPLAIN (ANALYZE, BUFFERS) ...` 分析慢SQL，发现其执行计划从之前的索引扫描变成了全表扫描，且 `Shared Hit Blocks` 比例极低（<10%），`Shared Read Blocks` 数量巨大。初步怀疑是统计信息不准或索引失效。但检查 `pg_stat_user_tables` 发现相关表的 `last_analyze` 时间很近，且索引状态正常。此时考虑可能是I/O子系统本身性能问题（C4-RC-01）。

**观察到的现象**: OB-028, OB-031, OB-003, OB-001

**执行的命令**:

```sql
iostat -x 1
```

```sql
SELECT query, total_time, calls FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;
```

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM ... WHERE ...;
```

```sql
SELECT schemaname, relname, last_analyze, last_autoanalyze FROM pg_stat_user_tables WHERE relname='target_table';
```

**关键发现**: 磁盘await高，慢SQL执行计划变为全表扫描，缓存命中率极低。

**考虑的假设**: C4-RC-01, B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (索引存在且状态正常), B1-RC-02 (统计信息近期已更新)

### 根因确认 [T+30m]

为了排除C4-RC-01（随机读负载突增），进一步分析I/O模式。使用 `pidstat -d 1` 观察数据库进程的I/O，发现读请求的KB_rd/s较大但相对稳定，未出现随机读的尖峰。同时，检查数据库关键内存配置。使用 `gsql -c 'SHOW shared_buffers;'` 发现其值仅为128MB。而该实例总内存为32GB，业务表总大小超过20GB。计算缓存命中率：`SELECT sum(blks_hit)*100/(sum(blks_hit)+sum(blks_read)) AS hit_ratio FROM dbe_perf.statement;`，结果低于15%。这表明shared_buffers严重不足，无法缓存热点数据，导致优化器因内存访问成本估算失真而选择全表扫描，进而引发大量物理I/O和磁盘延迟。

**确认根因**: C4-RC-03
**证据**: 1. `shared_buffers`配置仅为128MB，相对于20GB+的数据总量严重不足。2. 全局缓存命中率低于15%。3. 变慢的SQL执行计划显示极低的 `Shared Hit Blocks` 比例。4. 排除随机读负载突增的证据：iostat显示avgrq-sz较大，符合全表扫描的顺序读特征，且无并发随机读请求的异常峰值。

### 修复措施

在业务低峰期，动态调整 `shared_buffers` 参数，并重启数据库使配置生效。调整前评估了可用内存，避免设置过大影响操作系统缓存。

**修复操作**:

- 1. 备份原配置文件：`cp /gaussdb/data/db1/postgresql.conf /gaussdb/data/db1/postgresql.conf.bak.$(date +%Y%m%d)`
- 2. 修改配置文件：`sed -i "s/^shared_buffers = .*/shared_buffers = 8GB/" /gaussdb/data/db1/postgresql.conf`
- 3. 重启主库（计划内维护窗口）：`gs_ctl restart -D /gaussdb/data/db1 -M primary`
- 4. 重启后观察缓存命中率：`SELECT sum(blks_hit)*100/(sum(blks_hit)+sum(blks_read)) AS hit_ratio FROM dbe_perf.statement;`，命中率提升至85%以上。
- 5. 验证问题SQL执行计划恢复为索引扫描，响应时间恢复正常。
