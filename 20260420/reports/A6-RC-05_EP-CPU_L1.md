# 线程池配置不足引发CPU饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `16`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-05** → **OB-015**: 线程池配置的线程数（thread_pool_size）过小，而并发连接请求数远超此值。新到达的请求因无法分配到工作线程，只能在队列中等待，导致活跃线程数持续处于配置上限。
- **OB-015** → **OB-016**: 所有活跃线程都在满负荷处理高并发的短查询，这些查询多为CPU密集型操作（如索引扫描、排序）。由于线程数已饱和，CPU时间片被完全抢占，系统负载（load average）飙升，导致整体CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示某CN节点的CPU使用率持续超过95%，持续时间超过5分钟。通过gsql连接该CN节点，执行简单查询（如SELECT 1;）响应明显变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是慢查询或锁等待导致CPU堆积。登录问题CN节点，使用gsql连接，查询当前活跃会话和等待事件。

**观察到的现象**: OB-015, OB-016, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_001';"
```

```sql
top -H -p `head -1 /data/gaussdb/data/coordinator/postmaster.pid`
```

**关键发现**: 1. 发现大量会话状态为'active'，且执行的均为简单的业务查询（如根据主键查询）。2. wait_event_type多为'CPU'，无明显锁等待（如'Lock'）。3. 通过thread_wait_status视图和top命令，发现数据库工作线程数已达到上限且CPU占用率极高。4. 查询线程池状态，发现活跃线程数等于配置上限，且队列中有积压。

**考虑的假设**: C1-RC-02, B4-RC-01
**排除的假设**: C1-RC-02：虽然存在高并发短查询，但根本原因是处理查询的线程资源被限制，导致CPU在有限的线程上被过度争抢，而非单纯的查询数量多。

### 根因确认 [T+15m]

进一步检查线程池配置和当前负载，确认根因。

**确认根因**: A6-RC-05
**证据**: 1. 执行 `gsql -c 'SHOW thread_pool_size;'` 显示 thread_pool_size=16。2. 执行 `gsql -c 'SELECT count(*) FROM dbe_perf.thread_wait_status WHERE node_name='cn_001' AND thread_type='worker' AND status='running';'` 结果恒为16。3. 业务反馈此时段并发用户数约200。计算得出平均每个工作线程需处理超过12个并发连接，远超合理范围。线程池耗尽，新请求排队，所有CPU时间片被已分配的16个线程完全占用，导致CPU使用率告警。

### 修复措施

动态调整线程池大小以缓解当前压力，并评估长期配置。

**修复操作**:

- 1. 评估CN节点物理CPU核心数（如32核）。
- 2. 动态调整线程池参数（需重启生效，此为临时规避）：通过修改CN的postgresql.conf，将thread_pool_size从16调整为32（约为CPU核数）。
- 3. 通知业务方在低峰期重启该CN节点使配置生效：`gs_ctl restart -D /data/gaussdb/data/coordinator -Z coordinator`。
- 4. 重启后监控CPU使用率回落至正常水平（~40%），活跃线程数在20-28之间波动，队列积压消失。
- 5. 建议根据长期并发模式，将thread_pool_size设置为(CPU核数 * 2) 到 (CPU核数 * 4) 之间。
