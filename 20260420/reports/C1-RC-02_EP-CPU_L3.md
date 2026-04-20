# 业务高峰期间高并发短查询导致CPU饱和与响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-02** → **OB-018**: 业务应用端突发大量短查询请求，导致数据库连接数激增，pg_stat_activity中显示大量状态为‘active’的会话。
- **OB-018** → **OB-015**: 活跃会话数持续增加，达到并超过了数据库线程池（max_connections）的配置上限，导致所有可用线程资源被占满。
- **OB-015** → **OB-004**: 线程池饱和后，新的查询请求无法立即获得执行线程，需要在队列中等待，导致查询响应时间（RT）显著升高。
- **OB-004** → **OB-017**: 大量查询在队列中等待执行，形成了可运行队列，操作系统调度器感知到大量等待CPU的进程，导致系统平均负载（load average）持续高于CPU物理核心数。
- **OB-017** → **OB-016**: 高负载意味着大量进程在竞争CPU时间片，CPU上下文切换频繁，用户态CPU使用率（usr%）持续处于高位，整体CPU使用率超过90%。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过查询 dbe_perf.statement 视图，发现消耗CPU最高的SQL均为简单的点查或范围查询，执行计划显示使用了索引扫描（Index Scan），并未出现全表扫描（Seq Scan）。同时，检查 pg_stat_user_tables 未发现特定表的 seq_scan 计数在告警时段内有异常突增。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录问题节点，首先检查系统负载和数据库整体状态。

**观察到的现象**: OB-017, OB-018, OB-015

**执行的命令**:

```sql
top -H -p `head -1 /opt/gaussdb/data/postmaster.pid`
```

```sql
gsql -p 26000 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 26000 -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

**关键发现**: 1. 操作系统 load average 达到 24（机器为16核）。2. 数据库活跃会话数（active）高达 980，接近 max_connections(1000)上限。3. 活跃会话执行的SQL多为简单的SELECT语句，来自同一个业务应用。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01：初步怀疑是全表扫描，但检查活跃SQL和表扫描统计后排除。

### 根因确认 [T+15m]

深入分析SQL特征和资源消耗，确认根因。

**确认根因**: C1-RC-02
**证据**: 1. 执行 `gsql -p 26000 -c \"SELECT query, total_time/calls as avg_time, calls FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 20;\"`，发现大量调用次数（calls）极高、平均执行时间（avg_time）在毫秒级的简单查询。2. 与业务侧确认，告警时段正好对应其营销活动开始，应用端并发用户数激增，产生了海量的短查询请求。3. 检查 `pg_stat_activity` 中这些查询的等待事件，大部分为 `CPU`，而非 `IO` 或 `Lock`。这证实了CPU资源是被大量并发的轻量级查询所争抢。

### 修复措施

采取临时限流与长期优化结合的策略。

**修复操作**:

- 1. 紧急措施：通过应用侧或中间件对触发问题的业务接口进行限流，降低并发请求数。
- 2. 优化措施：建议业务方对高频查询接口增加结果缓存（如Redis），减少对数据库的直接冲击。
- 3. 配置评估：复盘 max_connections 设置，评估是否与业务峰值匹配，但需注意单纯调高可能加剧CPU争抢。
- 4. 监控加固：对 `pg_stat_activity` 中的活跃会话数和特定业务SQL的QPS设置监控告警。
