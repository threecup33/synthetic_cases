# 应用连接池配置不当导致线程池满，引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_attr` = `'256,4,(cpubind:0-3)'`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-04** → **OB-015**: 当应用发起的并发连接数超过线程池配置的线程数上限时，所有可用的工作线程都会被占用，导致活跃线程数达到配置上限。
- **OB-015** → **OB-014**: 由于所有工作线程均被占用，新到达的客户端连接请求无法立即分配到工作线程，只能进入等待队列，导致线程池队列积压。
- **OB-014** → **OB-016**: 积压的请求在队列中等待，而持有工作线程的活跃连接仍在持续处理查询（尽管可能变慢）。这些活跃线程为了处理积压请求和现有查询，会持续竞争CPU资源，导致CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，执行简单查询（如SELECT 1）响应明显变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是业务SQL问题或锁等待。使用gsql连接数据库，检查当前活动会话和锁信息。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) as waiting_count FROM dbe_perf.wait_events WHERE wait_status='waiting';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 发现大量会话状态为‘active’，但执行的查询并不复杂。锁等待数量很少，排除了锁竞争导致CPU高的可能。注意到活跃会话数量远超过通常水平。

**考虑的假设**: B1-RC-10, B2-RC-01
**排除的假设**: B1-RC-10 (连接数过高致资源争抢)：虽然连接数高，但检查发现CPU高并非由大量复杂查询的CPU争抢直接导致，而是线程调度问题。B2-RC-01 (等待行锁被其他事务阻塞)：锁等待事件极少，不是主要原因。

### 根因确认 [T+15m]

怀疑线程池配置或状态异常。检查线程池状态和配置，并与实际连接数对比。

**确认根因**: B4-RC-04
**证据**: 1. 查询线程池状态：`gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.threadpool_status;"`，结果显示‘listener’线程报告队列长度（queue size）持续为高数值（如数百）。2. 查询线程池配置：`gsql -d postgres -p 5432 -c "SHOW thread_pool_attr;"`，结果为‘256,4,(cpubind:0-3)’，即最大工作线程数为256。3. 查询当前总连接数：`gsql -d postgres -p 5432 -c "SELECT count(*) FROM dbe_perf.session;"`，结果超过400。4. 查询活跃工作线程数：结合系统视图和OS命令（`ps -eLf | grep gaussdb | grep worker | wc -l`），确认活跃工作线程数已达到配置的256上限。证据链表明：应用连接数（>400）超过了线程池工作线程数（256），导致所有线程被占满（OB-015），新请求排队（OB-014），线程持续繁忙处理请求和队列调度，引发CPU持续高负载（OB-016）。根本原因是应用端连接池配置的最大连接数过大，且未考虑数据库线程池容量。

### 修复措施

临时扩容线程池并优化应用连接配置。

**修复操作**:

- 1. 临时调整（需重启生效，评估后未立即执行）：规划在业务低峰期修改`thread_pool_attr`参数，适当增加工作线程数，例如从256调整为512。
- 2. 立即措施：联系应用团队，紧急调整应用连接池配置，将最大连接数限制下调至200（低于数据库线程池线程数），并确保连接池具备正确的回收和超时机制。
- 3. 监控调整后效果：应用配置生效后，观察`dbe_perf.threadpool_status`中的队列长度下降，CPU使用率逐渐恢复正常水平。
