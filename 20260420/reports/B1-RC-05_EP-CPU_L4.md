# 核心交易表索引膨胀与高并发共同导致CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `autovacuum` = `on`
  - `autoanalyze` = `on`
  - `work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 索引长期未进行REINDEX维护，导致索引页内产生大量死元组和碎片，索引物理大小远大于逻辑大小，索引扫描效率低下，索引膨胀率（bloat ratio）显著升高。
- **OB-008** → **OB-001**: 由于索引膨胀严重，优化器估算的索引扫描成本变得不准确，可能错误地认为全表扫描的成本低于索引扫描，导致执行计划选择全表扫描而非索引扫描。
- **OB-001** → **OB-004**: 对核心业务大表进行全表扫描，需要读取和处理的数据量急剧增加，导致单个查询的响应时间显著变长。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大，导致大量并发连接涌入数据库，每个连接都在执行查询，使得pg_stat_activity视图中显示大量状态为‘active’的会话。
- **OB-004** → **OB-018**: 查询响应时间变长，导致每个查询占用连接和线程的时间增加，使得在单位时间内，处于‘active’状态的会话数累积增多。
- **OB-018** → **OB-017**: 大量活跃查询并发执行，每个查询都需要CPU资源进行计算（如过滤、聚合），导致系统负载队列中等待CPU的进程数激增，load average指标超过物理CPU核数。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据块，产生密集的随机I/O请求，超出存储子系统的处理能力，导致I/O等待队列变长，磁盘await指标持续升高。
- **OB-017** → **OB-016**: 高负载意味着大量进程在CPU运行队列中等待，CPU需要频繁进行上下文切换以处理这些进程，导致用户态CPU使用率持续处于高位。
- **OB-028** → **OB-016**: 高磁盘I/O等待导致进程在等待I/O完成时处于不可中断睡眠状态，当I/O完成后，这些进程被唤醒并立即需要CPU进行处理，这种突发性的进程唤醒加剧了CPU的争抢和利用率。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: DBA使用gsql连接数据库，查询`dbe_perf.statement`视图，发现慢查询的原始SQL语句中WHERE条件涉及的列上均存在索引。进一步使用`\d+ table_name`命令确认索引定义存在且未被禁用。因此排除缺少索引的可能性。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: DBA检查`postgresql.conf`，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_stat_all_tables`，发现目标表的`last_analyze`和`last_autoanalyze`时间均在最近24小时内，且`n_mod_since_analyze`值不高，表明统计信息收集正常，未严重滞后。因此排除统计信息过时导致计划突变的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%达10分钟，load average达到32（机器为16核）。业务侧反馈核心交易查询响应缓慢，部分前端请求超时。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+10m]

DBA首先登录主节点，使用top命令确认是`gaussdb`进程导致CPU高。随后通过gsql连接数据库进行深入排查。

**观察到的现象**: OB-018, OB-001, OB-004

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables WHERE seq_tup_read > 1000000 ORDER BY seq_tup_read DESC LIMIT 5;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, tablename, attname FROM pg_stats WHERE tablename='core_transaction' AND attname='txn_date';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, tablename, last_analyze, last_autoanalyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE relname='core_transaction';"
```

**关键发现**: 1. `pg_stat_activity`显示有超过200个活跃查询，且大部分都在查询`core_transaction`表。2. `pg_stat_user_tables`显示`core_transaction`表的`seq_scan`和`seq_tup_read`值异常高，但该表在`txn_date`列上存在索引`idx_txn_date`。3. 统计信息显示`last_autoanalyze`为2小时前，`n_mod_since_analyze`仅为1000+。

**考虑的假设**: B1-RC-01, B1-RC-02, B1-RC-10
**排除的假设**: B1-RC-01 (通过检查确认索引存在), B1-RC-02 (通过检查确认统计信息近期已收集)

### 根因确认 [T+30m]

排除常见原因后，DBA怀疑是索引本身效率问题。进一步检查索引状态和系统I/O。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, tablename, indexrelname, pg_relation_size(indexrelid) as index_size, pg_stat_get_live_tuples(relid) as live_tuples FROM pg_stat_user_indexes WHERE indexrelname='idx_txn_date';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.statement WHERE query LIKE '%core_transaction%' ORDER BY total_time DESC LIMIT 3;"
```

```sql
iostat -x 1 5
```

**确认根因**: B1-RC-05, B1-RC-10
**证据**: 1. 查询发现`idx_txn_date`索引大小异常，达到15GB，而表活跃元组仅5000万，估算的健康索引大小应远小于此，表明索引膨胀严重。2. `dbe_perf.statement`中慢查询的执行计划显示为`Seq Scan on core_transaction`，优化器未选择膨胀的索引。3. `iostat`显示`await`持续在50ms以上，`%util`接近100%，证实I/O瓶颈。4. 结合之前发现的超过200个活跃连接，确认高并发加剧了资源争抢。根因是索引长期未REINDEX维护导致膨胀失效，同时过高的连接并发放大了性能问题。

### 修复措施

采取临时缓解和根本修复措施。

**修复操作**:

- 1. 临时措施：在业务低峰期，通过gsql执行`REINDEX INDEX CONCURRENTLY idx_txn_date;`在线重建膨胀索引。
- 2. 优化连接池：协调应用团队将数据库连接池最大连接数从800下调至300，减少并发争抢。
- 3. 建立预防机制：将索引膨胀率检查加入日常巡检脚本，定期对膨胀率超过30%的索引进行重建。
- 4. 监控增强：对核心表的索引大小与表大小比率设置监控告警。
