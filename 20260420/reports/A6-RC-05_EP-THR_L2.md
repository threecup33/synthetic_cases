# 主备集群因线程池耗尽导致业务查询排队积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-05** → **OB-015**: 线程池大小（thread_pool_size）配置为固定值，当并发请求数超过此上限时，所有工作线程均被占用，导致活跃线程数达到配置上限。
- **OB-015** → **OB-004**: 所有工作线程被慢查询或长事务占用，新提交的查询请求无法立即获得线程资源执行，只能在队列中等待，导致其端到端响应时间（包含等待时间）显著升高。
- **OB-004** → **OB-014**: 由于查询响应时间变长，单个请求占用线程的时间增加，线程释放速度变慢。同时，新请求持续到达，导致等待执行的请求在队列中不断累积，形成积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点连接池队列长度持续超过阈值，大量业务请求超时。通过gsql连接数据库执行简单查询，响应时间从毫秒级变为数秒。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库连接和活跃会话状态，排除网络和连接数超限问题。然后检查系统负载和锁等待情况。

**观察到的现象**: OB-015, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status != 'none';"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_size;"
```

```sql
top -H -p `head -1 /data/gaussdb/data/postmaster.pid`
```

**关键发现**: 1. 总连接数未超过max_connections。2. 大量会话状态为'active'，且查询执行时间较长。3. 未发现严重的锁等待。4. thread_pool_size配置为64。5. 操作系统层面观察到约64个数据库工作线程处于运行状态，CPU使用率较高。

**考虑的假设**: B3-RC-01, B1-RC-10
**排除的假设**: B3-RC-01: 检查pg_locks和等待事件视图，未发现大量会话等待同一锁资源。, B1-RC-10: 总连接数（约200）远小于max_connections（1000），且线程池模式下的资源争抢主要看工作线程数，而非连接数。

### 根因确认 [T+15m]

结合线程池配置和活跃线程数，确认根本原因是线程池资源耗尽。进一步分析发现，业务高峰期的并发请求数峰值超过70，而thread_pool_size仅为64。部分复杂报表查询执行时间超过1分钟，长时间占用工作线程，导致后续快速查询也无法获得线程资源，全部进入队列等待。

**确认根因**: A6-RC-05
**证据**: 1. `SHOW thread_pool_size;` 返回值为64。2. `SELECT count(*) FROM dbe_perf.session_stat WHERE state = 'active';` 返回值持续为64。3. 通过`dbe_perf.thread_pool_status`视图（或系统线程观察）确认所有工作线程均被占用，且队列长度（`dbe_perf.global_thread_pool_status`中的`reserved_threads`或等待队列指标）持续增长。这直接证明了线程池容量不足，新请求无法被及时处理。

### 修复措施

临时扩容线程池，并优化慢查询。长期需要调整线程池大小并建立慢查询治理机制。

**修复操作**:

- 业务低峰期，通过gsql动态调整参数（需重启生效的参数在配置文件中修改）：`gs_guc reload -Z datanode -N all -I all -c 'thread_pool_size=128'`
- 针对识别出的慢查询（执行时间>10s），与开发团队共同分析，通过添加索引、优化SQL写法进行改进。
- 在配置文件中永久修改thread_pool_size，并评估设置`thread_pool_attr='64,64,（cn）'`（如果版本支持更细粒度控制）。
