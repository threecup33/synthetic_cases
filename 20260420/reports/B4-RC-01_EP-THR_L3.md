# GaussDB主备集群因线程池配置不足导致连接被拒与查询积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `'16,2,0'`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_attr）配置过低，当并发连接请求超过此上限时，所有可用线程立即被占用，导致活跃线程数持续处于配置上限。
- **OB-015** → **OB-004**: 活跃线程数达到上限后，新的查询请求无法立即获得执行线程，必须在队列中等待，导致查询的整体响应时间（包括等待时间）显著升高。
- **OB-004** → **OB-005**: 由于线程资源紧张，部分已获得线程的查询在执行过程中，也可能因为需要等待I/O或锁等资源而阻塞，而其他查询因无可用线程无法执行，从外部观察表现为大量语句长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-042**: 长时间运行的语句占用了所有线程且不释放，同时线程池队列也积压了大量请求。当新的客户端连接尝试建立时，连接管理器因无法分配资源处理新连接，直接拒绝连接请求。
- **OB-042** → **OB-014**: 连接被拒绝是最终的用户可见表象。其背后的直接原因是线程池队列已满且无处理能力，导致新的请求（包括连接请求和SQL请求）在队列中积压，无法被处理。监控系统捕获到线程池队列长度持续大于0且不断增长，触发告警。

## 误导假设

### 假设 1: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，发现长时间处于‘active’状态的会话，其当前执行的SQL并非复杂查询或大数据量操作，且 `state` 字段多为‘idle in transaction’或简单的点查询。进一步使用 `gsql` 连接后执行 `EXPLAIN ANALYZE` 分析这些‘running’语句，其执行计划简单，执行时间均在毫秒级，排除了因SQL本身性能问题导致线程被长期占用的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警，显示业务应用大量连接数据库失败，报错“FATAL: sorry, too many clients already”。同时，线程池监控指标显示队列深度持续超过100并增长。

**观察到的现象**: OB-014, OB-042

### 排查过程 [T+5m]

DBA通过运维跳板机尝试使用gsql连接数据库，同样被拒绝。通过连接到本地socket方式（gsql -d postgres -p 5432）登录主库。首先检查当前活跃会话和状态。

**观察到的现象**: OB-015, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001';"
```

**关键发现**: 发现 `pg_stat_activity` 中大量会话状态为 ‘active’，但数量并未达到max_connections(500)上限，仅有约30个。`dbe_perf.thread_wait_status` 显示 `thread_pool_busy` 线程数持续为16（最大值），且 `thread_pool_waiting` 数量巨大。

**考虑的假设**: B4-RC-02, B4-RC-01
**排除的假设**: B4-RC-02 (证据见red_herrings部分)

### 根因确认 [T+20m]

排除慢查询可能性后，聚焦于线程池配置。检查当前线程池实际运行参数和配置参数。

**确认根因**: B4-RC-01
**证据**: 执行 `gsql -c 'SHOW thread_pool_attr;'` 显示结果为 `'16,2,0'`，即最大工作线程数为16，分组数为2。对比业务峰值的并发请求监控，常态并发在80-100。同时，查询 `pg_stat_activity` 中 `wait_event` 字段，大量会话在等待 `thread pool queue`，而非具体的锁或I/O事件。这证实了根本原因是线程池最大线程数(16)配置远低于业务实际并发需求，导致线程资源迅速耗尽，请求队列积压，最终引发连接被拒绝。

### 修复措施

动态调整线程池配置以缓解问题，并规划永久性配置变更。

**修复操作**:

- 1. 在线调整线程池参数（需重启生效，故先设置并准备重启窗口）：`gs_guc reload -Z datanode -N all -I all -c 'thread_pool_attr=\'64,4,0\''`
- 2. 在低峰期，使用 `cm_ctl` 依次重启主备DN节点使配置生效：`cm_ctl restart -n 节点名`
- 3. 重启后监控线程池队列深度和活跃线程数，确认队列积压消失，连接恢复。
- 4. 根据业务历史并发模型，重新评估并固化 `thread_pool_attr` 及 `max_connections` 参数。
