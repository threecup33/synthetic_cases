# 业务突发随机读导致磁盘I/O瓶颈，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-01** → **OB-028**: 业务应用突然发起大量基于非索引列的随机点查询，导致数据库需要从磁盘读取大量离散的数据页，磁盘I/O队列深度增加，平均等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续处于高位，导致所有依赖磁盘读写的查询（包括原本在内存中的查询因cache miss而需要读盘）的响应时间都显著增加，应用端出现大量超时告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务接口响应时间（P99）从平时的100ms内飙升至5秒以上，应用日志中出现大量数据库查询超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录主库，首先检查是否有锁等待或慢查询堆积。使用gsql连接数据库，查询当前活动会话和等待事件。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, count(*) FROM pg_stat_activity GROUP BY 1,2,3,4,5 ORDER BY count(*) DESC;"
```

**关键发现**: 发现大量会话状态为‘active’，等待事件类型多为‘IO’，具体为‘DataFileRead’。没有发现明显的锁等待（wait_event_type 不为 ‘Lock’）。活跃会话数在正常范围内，但查询普遍执行缓慢。

**考虑的假设**: B2-RC-01, B1-RC-01
**排除的假设**: 假, 设, B, 2, -, R, C, -, 0, 1, （, 等, 待, 行, 锁, ）, 被, 排, 除, ，, 因, 为, w, a, i, t, _, e, v, e, n, t, _, t, y, p, e, 未, 显, 示, 锁, 等, 待, 。, 假, 设, B, 1, -, R, C, -, 0, 1, （, 缺, 少, 索, 引, 导, 致, 全, 表, 扫, 描, ）, 被, 部, 分, 排, 除, ，, 因, 为, 检, 查, 了, 几, 个, 慢, 查, 询, 的, 执, 行, 计, 划, （, 通, 过, E, X, P, L, A, I, N,  , A, N, A, L, Y, Z, E, ）, ，, 发, 现, 它, 们, 确, 实, 使, 用, 了, 索, 引, ，, 但, 执, 行, 时, 间, 依, 然, 很, 长, ，, 且, 计, 划, 中, 显, 示, 大, 量, ‘, H, e, a, p,  , F, e, t, c, h, e, s, ’, 和, 较, 高, 的, ‘, I, /, O,  , R, e, a, d,  , T, i, m, e, ’, 。

### 根因确认 [T+15m]

怀疑是存储I/O性能问题。在数据库服务器上使用iostat命令观察磁盘指标，同时查询GaussDB内部统计信息，确认I/O负载来源。

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement WHERE query like '%目标表%' ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, heap_blks_read, heap_blks_hit, idx_blks_read, idx_blks_hit FROM pg_statio_user_tables WHERE schemaname NOT LIKE 'pg_%' AND schemaname != 'information_schema' ORDER BY heap_blks_read DESC LIMIT 10;"
```

**确认根因**: C4-RC-01
**证据**: 1. iostat输出显示，数据盘（/dev/sdb）的`%util`持续接近100%，`await`指标高达200ms以上（正常应<20ms），`r/s`（每秒读请求数）异常高，且`avgqu-sz`（平均队列长度）很大。这表明磁盘存在严重的随机读排队。2. 从`pg_statio_user_tables`视图发现，业务核心表`user_behavior`的`heap_blks_read`（从磁盘读取的堆块数）在短时间内激增了数百万，而`heap_blks_hit`（从缓存命中的堆块数）增长缓慢，缓存命中率急剧下降。3. 与业务研发确认，在故障发生前几分钟，上线了一个新功能，该功能会高频地根据用户ID（非聚集索引键）和随机时间戳范围查询`user_behavior`表，产生了海量的随机I/O请求，超出了存储的IOPS处理能力。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 1. 【紧急】与业务方协调，临时下线引发高随机读的新功能模块，并通过gsql执行`SELECT pg_cancel_backend(pid)`终止部分相关慢查询会话，快速降低I/O压力。
- 2. 【观察】下线后，通过iostat观察到磁盘`await`和`%util`迅速下降，应用响应时间恢复正常。
- 3. 【优化】建议业务方优化查询模式：a) 考虑增加复合索引（user_id, timestamp）以减少回表所需的随机读。b) 对历史冷数据归档，减少单表体积。c) 评估升级存储硬件（如使用更高IOPS的SSD）或调整数据库shared_buffers以提升缓存能力。
