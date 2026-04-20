# 线程池配置不足导致业务高峰期查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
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
  - `thread_pool_size` = `16`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_size）配置过低，当并发查询请求数超过此阈值时，所有可用线程均被占用，导致活跃线程数持续处于上限。
- **OB-015** → **OB-014**: 由于所有活跃线程均被占用，新到达的查询请求无法立即获取线程资源执行，只能进入线程池的等待队列中排队，导致队列长度不断增长，形成积压。
- **OB-014** → **OB-004**: 查询请求在队列中等待分配线程的时间被计入其总响应时间。队列积压越严重，等待时间越长，导致从应用视角观察到的查询响应时间（RT）显著升高，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控显示，多个核心服务的数据库查询平均响应时间（P99）在业务高峰期（上午10:00）从平时的50ms左右突然飙升至超过5秒，大量请求超时，用户投诉激增。告警平台触发‘查询响应时间异常’告警。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查是否存在资源瓶颈或锁等待。通过gsql连接数据库，查询当前活动会话和资源使用情况。

**观察到的现象**: OB-015, OB-014

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001' AND thread_name LIKE 'worker%';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%thread_pool%';"
```

**关键发现**: 1. `pg_stat_activity`显示大量会话状态为‘active’，但未发现明显的锁等待事件（如`Lock`）。2. `dbe_perf.wait_events`中未出现高锁等待。3. `dbe_perf.thread_wait_status`显示所有worker线程（共16个）状态均为‘running’，且`queue_size`列显示当前等待队列长度高达120。4. `thread_pool_size`参数值为16。

**考虑的假设**: B2-RC-01, B4-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞) - 排除原因：`dbe_perf.wait_events`视图未显示显著的锁等待事件，且`pg_locks`查询未发现大量阻塞链。

### 根因确认 [T+15m]

结合观测数据，确认问题根源在于线程池配置。进一步分析业务并发量与配置的匹配度。

**确认根因**: B4-RC-01
**证据**: 关键证据：1. `thread_pool_size`配置为16，而`dbe_perf.thread_wait_status`显示活跃worker线程数已达上限（16）。2. 线程池队列积压（queue_size=120）直接证明了并发请求数远超线程池处理能力。3. 业务日志显示，问题发生时应用并发连接数峰值约为180，远大于16个线程。这导致大部分查询必须在队列中等待，响应时间必然升高。配置参数`max_connections=500`允许大量连接建立，但`thread_pool_size=16`严重限制了并发执行能力，形成瓶颈。

### 修复措施

临时扩容线程池以缓解当前压力，并评估长期配置方案。

**修复操作**:

- 1. 评估主节点CPU资源（32核），决定临时将`thread_pool_size`从16调整为64。使用gsql执行：`ALTER SYSTEM SET thread_pool_size TO 64; SELECT pg_reload_conf();`
- 2. 调整后，持续监控`dbe_perf.thread_wait_status`，观察到活跃线程数增加，队列积压（queue_size）迅速下降至个位数。
- 3. 应用监控显示查询响应时间在5分钟内回落至正常水平。
- 4. 后续与开发团队沟通，根据业务常态并发量和服务器CPU核数，重新评估并制定了`thread_pool_size`为128的长期配置，并计划在下一个维护窗口应用。
