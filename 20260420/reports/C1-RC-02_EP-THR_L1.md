# 高并发短查询导致CPU争抢与线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `'16,2,(nobind)'`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-02** → **OB-016**: 业务应用突发大量短查询，每个查询都需要解析、优化、执行，这些操作主要由CPU完成。高并发下，大量查询线程同时竞争CPU时间片，导致CPU使用率持续超过90%。
- **OB-016** → **OB-014**: CPU资源饱和导致每个查询的处理时间（包括等待CPU调度的时间）变长。线程池中的工作线程被长时间占用，无法及时处理新到达的连接请求，导致连接请求在队列中积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警，显示数据库主节点连接池队列积压，大量应用连接请求超时或被拒绝。通过gsql连接数据库时响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录问题主节点，首先检查线程池状态和活跃会话。

**观察到的现象**: OB-014, OB-015, OB-016, OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/ | cut -d' ' -f2`
```

**关键发现**: 1. `dbe_perf.global_threadpool_status` 显示 `waiting_task_cnt` 队列长度持续超过100。2. `pg_stat_activity` 显示大量 `active` 状态的会话。3. `top` 命令显示 `gaussdb` 进程的多个子线程CPU使用率总和接近100%，系统负载（load average）远高于CPU核数。

**考虑的假设**: B4-RC-01, B4-RC-02, C1-RC-02
**排除的假设**: B4-RC-01 (线程池大小配置不足)：检查配置 `thread_pool_attr` 为 '16,2,(nobind)'，对于当前规格是合理的，且历史负载下未出现此问题。, B4-RC-02 (大量慢查询长期占用线程)：通过 `pg_stat_activity` 查看 `query` 字段和 `state_change` 时间，发现大量会话执行的是简单的 `SELECT` 语句，但执行时间因等待而变长，并非固有的慢查询。

### 根因确认 [T+15m]

进一步分析查询模式和系统资源，确认CPU是瓶颈源头。

**确认根因**: C1-RC-02
**证据**: 1. 执行 `gsql -d postgres -c \"SELECT query, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY query ORDER BY count DESC LIMIT 5;\"`，发现排名前几的都是对几个核心业务表的简单点查或范围查询，本身执行计划高效（使用索引）。2. 使用 `pidstat -p `pidof gaussdb` 1 10` 观察，`%usr`（用户态CPU）使用率持续在95%以上，而 `%iowait` 几乎为0，排除I/O瓶颈。3. 与应用团队确认，当时正在进行一场营销活动，业务请求量达到平日的5倍以上。综合判断为突发的高并发短查询导致CPU资源被激烈争抢。

### 修复措施

临时扩容应用连接池并启用查询缓存，长期优化查询和考虑硬件升级。

**修复操作**:

- 1. 紧急联系应用侧，临时调整应用连接池策略，增加客户端重试机制和短暂延迟，以错峰降低瞬间并发压力。
- 2. 评估后，在业务低峰期调整数据库参数 `thread_pool_attr`，适当增加分组数，但此操作效果有限，因为根本瓶颈在CPU。
- 3. 建议业务层对部分热点查询结果使用应用层缓存（如Redis），减少对数据库的直接查询。
- 4. 长期规划：对数据库服务器进行CPU资源扩容，并考虑使用读写分离架构，将部分读流量分到备库。
