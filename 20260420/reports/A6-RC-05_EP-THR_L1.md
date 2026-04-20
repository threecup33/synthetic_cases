# 线程池配置不足导致业务高峰期连接排队积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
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
  - `thread_pool_size` = `16`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-05** → **OB-015**: 线程池配置的线程总数（thread_pool_size）过小，而并发连接请求数持续超过此上限，导致所有工作线程均被占用，活跃线程数达到配置上限。
- **OB-015** → **OB-014**: 所有工作线程被占用后，新到达的客户端连接请求无法立即获得处理线程，只能进入线程池的等待队列中排队，导致队列长度不断增长，形成积压。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个应用服务连接到数据库的响应时间（P99）从平时的10ms内飙升至5秒以上，部分连接请求超时失败。DBA收到告警后，尝试通过gsql连接数据库，发现连接建立缓慢，有时会卡住数秒。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先通过gsql连接到主库，检查数据库整体状态。发现连接数并未达到max_connections上限，但大量会话状态为‘active’。进一步检查线程池状态。

**观察到的现象**: OB-015, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_size;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

**关键发现**: 1. 活跃会话数（active）为16个，与thread_pool_size配置值一致。2. dbe_perf.global_threadpool_status视图显示，waiting_request_count（等待队列中的请求数）高达数百，且持续增长。3. thread_pool_size配置为16，而max_connections为1000。

**考虑的假设**: B1-RC-10, B4-RC-02
**排除的假设**: B1-RC-10 (连接数过高致资源争抢)：检查pg_stat_activity，总连接数约为200，远未达到max_connections上限，且CPU、内存使用率正常，排除单纯连接数过高问题。, B4-RC-02 (大量慢查询长期占用线程)：检查活跃会话的执行语句，多为简单的点查和更新，执行计划正常，单条语句执行时间在正常范围内（<100ms），并非长期不释放的慢查询。

### 根因确认 [T+15m]

结合监控发现，问题发生在业务流量高峰时段。线程池状态显示所有16个工作线程均处于忙碌状态（active），而新的连接请求在队列中等待。根本原因在于线程池的容量（thread_pool_size=16）配置过低，无法承载高峰期的并发请求压力。当并发活跃请求超过16个时，超出部分全部进入队列等待，导致响应时间飙升。

**确认根因**: A6-RC-05
**证据**: 1. `SHOW thread_pool_size;` 返回值为16。2. `dbe_perf.global_threadpool_status` 显示 `group_thread_count`（组内总线程数）为16，`waiting_request_count` 持续高位。3. 业务监控显示并发请求峰值超过50，远超线程池容量。三者结合证实线程池容量是瓶颈。

### 修复措施

在业务低峰期，动态调整线程池大小参数，并评估服务器资源以确定合理值。

**修复操作**:

- 评估主库节点的CPU核心数（32核）和内存使用情况，确定可适当增加线程数。
- 执行在线参数修改：`gsql -d postgres -c \"ALTER SYSTEM SET thread_pool_size TO 64;\"`。
- 通知业务方参数已调整，观察监控。连接队列积压迅速下降，应用响应时间恢复正常。
- 将参数变更写入配置文件postgresql.conf，确保重启后生效。
