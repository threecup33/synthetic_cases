# 线程池配置不足导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_attr` = `16, 1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-01** → **OB-014**: 线程池最大线程数（thread_pool_attr）配置过低，当并发连接请求超过可用线程数时，新请求无法立即获得处理线程，只能在队列中等待，导致队列积压。
- **OB-014** → **OB-004**: 查询请求在队列中等待分配线程的时间被计入总响应时间，导致应用感知的查询响应时间显著升高，甚至触发应用端超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个关键业务接口的数据库查询平均响应时间从平时的50ms左右飙升至5秒以上，大量请求超时，用户投诉激增。告警集中在其中一个CN节点。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录告警CN节点，首先检查数据库负载和资源使用情况。

**观察到的现象**: OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
top -n 1 -b | head -20
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_001';"
```

```sql
gsql -d postgres -c "SELECT current_setting('thread_pool_attr');"
```

```sql
gsql -d postgres -c "SELECT current_setting('max_connections');"
```

**关键发现**: 活跃会话数约150个，并未达到max_connections上限。CPU使用率约60%，未饱和。但thread_wait_status视图显示大量会话状态为‘waiting in thread pool queue’。线程池配置为‘16,1024’，即最大16个工作线程，队列长度1024。

**考虑的假设**: C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-02（高并发短查询CPU争抢）：CPU使用率未达90%，且top显示iowait不高，排除CPU瓶颈。, B4-RC-02（大量慢查询长期占用线程）：检查dbe_perf.session_stat，未发现执行时间特别长的慢查询，大部分活跃查询的等待状态是‘waiting in thread pool queue’，而非执行状态。

### 根因确认 [T+15m]

结合配置和现象，确认根因为线程池工作线程数配置不足。

**确认根因**: B4-RC-01
**证据**: 1. 并发活跃会话数（~150）远超线程池工作线程数（16）。2. dbe_perf.thread_wait_status明确显示大量会话在‘waiting in thread pool queue’。3. 业务高峰期的并发请求模型是大量短平快的OLTP查询，需要快速获取线程执行，但线程数瓶颈导致请求在队列中堆积，响应时间线性增长。

### 修复措施

动态调整线程池配置，并评估长期优化方案。

**修复操作**:

- 使用gs_guc reload命令在线调整thread_pool_attr参数：gs_guc reload -Z coordinator -N cn_001 -D /gaussdb/data/db1 -c "thread_pool_attr='64,1024'"
- 调整后监控dbe_perf.thread_wait_status，观察到队列等待会话数迅速下降。
- 应用监控显示查询响应时间在1分钟内恢复至正常水平。
- 后续计划：结合业务历史并发峰值，重新评估并固化各CN节点的线程池配置。
