# 大量并发全表扫描导致CPU资源耗尽，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-01** → **OB-001**: 应用层多个会话同时执行未经优化的查询，导致数据库执行计划中大量出现全表扫描操作。
- **OB-001** → **OB-016**: 全表扫描需要顺序读取大量数据页并进行处理，是CPU密集型操作。大量并发全表扫描同时执行，导致数据库进程CPU使用率持续处于高位。
- **OB-016** → **OB-004**: CPU资源成为瓶颈，所有需要CPU进行计算的查询（包括非全表扫描的查询）都因CPU争抢而排队等待，导致整体查询响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务接口响应时间（P99）从平时的100ms内飙升至5秒以上，用户投诉页面加载缓慢。通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库整体负载和等待事件，排除锁等待、I/O等常见问题。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, wait_event_type, wait_event, state FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
top -c -p $(head -1 /proc/$(pidof gaussdb)/stat | awk '{print $4}')
```

**关键发现**: 1. pg_stat_activity显示大量活跃查询（state='active'），但wait_event_type多为NULL或CPU，无明显锁等待。2. top命令显示gaussdb进程CPU使用率持续在95%以上，系统load average达到16（8核CPU）。

**考虑的假设**: C1-RC-02, C1-RC-03, C1-RC-05
**排除的假设**: C1-RC-02：高并发短查询通常CPU使用率呈脉冲状，且查询本身执行快，与观察到的持续高CPU和慢查询现象不符。, C1-RC-03：检查autovacuum相关视图（SELECT * FROM pg_stat_progress_vacuum;），未发现大量autovacuum进程运行。, C1-RC-05：检查当前运行的查询，未发现大量包含复杂排序（ORDER BY）或聚合（GROUP BY）的语句。

### 根因确认 [T+15m]

深入分析当前正在执行的查询语句及其执行计划，定位CPU消耗的具体来源。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT queryid, query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE non_indexed_column = 'some_value';" -- 模拟一个典型慢查询
```

```sql
gsql -d postgres -c "SELECT relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables WHERE seq_scan > 1000 ORDER BY seq_tup_read DESC LIMIT 5;"
```

**确认根因**: C1-RC-01
**证据**: 1. statement视图显示，消耗总时间（total_time）最高的几条查询，都是对几个百万级大表的查询，且shared_blks_read（物理读）值极高，shared_blks_hit（缓存命中）值极低。2. 对其中一条查询执行EXPLAIN，显示执行计划为Seq Scan on large_table，执行时间长达数秒。3. pg_stat_user_tables显示，这几个大表的seq_scan（全表扫描次数）和seq_tup_read（全表扫描行数）在过去几分钟内急剧上升。结合之前观察到的持续高CPU，确认根因为应用层突发的大量并发查询，因缺少合适索引或使用了非索引字段过滤，导致数据库执行大量全表扫描，耗尽了CPU资源。

### 修复措施

临时通过限制并发和应用降级缓解，长期通过优化索引解决。

**修复操作**:

- 1. 紧急与应用团队沟通，临时停止触发全表扫描的批处理任务或非核心查询，降低数据库并发负载。
- 2. 在业务低峰期，对高频查询语句中使用的过滤字段（non_indexed_column）创建索引：CREATE INDEX idx_large_table_column ON large_table(non_indexed_column);
- 3. 建议应用优化查询逻辑，避免在WHERE条件中使用非索引字段或函数转换。
- 4. 考虑调整数据库参数如effective_cache_size，帮助优化器更准确地选择索引扫描。
