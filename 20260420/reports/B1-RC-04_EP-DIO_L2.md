# work_mem配置过低导致并发排序查询引发磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `4MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如默认4MB），当并发执行的查询需要进行排序、哈希连接或聚合操作时，所需内存超出work_mem限制，优化器被迫将中间结果写入磁盘临时文件，导致大量temp files生成。
- **OB-002** → **OB-004**: 由于排序/哈希操作需要频繁读写磁盘临时文件，相比纯内存操作，I/O延迟成为主要瓶颈，导致单个查询的响应时间显著增加，用户感知到查询变慢。
- **OB-004** → **OB-028**: 大量并发查询同时因内存不足而进行磁盘排序，产生密集的临时文件I/O请求，导致存储设备的I/O队列深度增加，平均等待时间（await）持续处于高位，系统监控触发磁盘I/O等待率高的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点所在服务器的磁盘I/O等待率（await）持续超过50ms，远高于正常基线（<10ms）。同时，业务侧反馈多个报表查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主节点，首先检查系统级I/O状态，确认是数据库进程导致的高I/O。然后排查数据库内部可能产生大量I/O的源头。

**观察到的现象**: OB-002, OB-004

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY used_memory DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

**关键发现**: 1. iostat显示磁盘util接近100%，await高达80ms。2. 活动会话中有多个涉及ORDER BY和GROUP BY的复杂报表查询。3. pg_stat_database显示当前数据库的temp_files和temp_bytes在过去一小时内激增。4. session_memory_detail显示多个会话的work_mem使用已接近上限。5. work_mem参数为默认的4MB。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-04
**排除的假设**: C, 4, -, R, C, -, 0, 1, （, 随, 机, 读, 负, 载, 突, 增, ）, ：, 检, 查, p, g, _, s, t, a, t, _, s, t, a, t, e, m, e, n, t, s, ，, 高, 负, 载, 查, 询, 主, 要, 是, 报, 表, 类, 分, 析, 查, 询, ，, 并, 非, 随, 机, 点, 查, 。, C, 4, -, R, C, -, 0, 2, （, c, h, e, c, k, p, o, i, n, t, 致, I, /, O, 突, 发, ）, ：, 检, 查, p, g, _, s, t, a, t, _, b, g, w, r, i, t, e, r, ，, c, h, e, c, k, p, o, i, n, t, 写, 入, 频, 率, 和, 量, 在, 正, 常, 范, 围, ，, 且, 告, 警, 持, 续, 而, 非, 周, 期, 性, ，, 与, c, h, e, c, k, p, o, i, n, t, 特, 征, 不, 符, 。

### 根因确认 [T+20m]

结合temp_files激增和work_mem配置过低的现象，深入分析一个典型慢查询的执行计划，确认排序阶段使用了磁盘排序。

**确认根因**: B1-RC-04
**证据**: 使用gsql对其中一个慢查询执行EXPLAIN (ANALYZE, BUFFERS)，在输出计划中观察到‘Sort Method: external merge Disk: 10240kB’的提示，明确显示排序因内存不足使用了外部归并排序到磁盘。同时，统计当前并发执行类似查询的数量，计算其总内存需求远超配置的work_mem * 并发数，证实work_mem不足是导致大量磁盘临时文件生成和I/O拥堵的根本原因。

### 修复措施

临时调整work_mem参数以缓解问题，并评估长期优化方案。

**修复操作**:

- 在业务低峰期，使用gsql连接数据库，执行 SET work_mem TO '64MB'; （此为会话级调整，用于验证效果）。观察典型查询，磁盘排序消失，响应时间恢复正常。
- 根据服务器总内存和并发查询模式，评估并修改postgresql.conf中的work_mem参数为‘32MB’。使用gs_ctl reload使配置生效。
- 建议应用层对部分超大规模排序查询进行业务拆分或优化，并考虑为常用排序字段增加索引（B1-RC-01），从根源上减少排序开销。
