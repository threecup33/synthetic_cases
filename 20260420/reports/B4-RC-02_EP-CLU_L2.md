# 慢查询耗尽线程池致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_size` = `8`
  - `thread_pool_attr` = `4,4,32`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个并发执行的复杂查询（如多表关联、全表扫描）执行时间过长，导致线程池中的工作线程被长时间占用，无法释放给新连接使用，最终使得活跃线程数达到配置的最大值（thread_pool_size * thread_pool_attr）。
- **OB-015** → **OB-014**: 当所有工作线程都被慢查询占用后，新到达的客户端连接请求无法立即分配到工作线程，只能进入线程池的等待队列。随着新请求不断到达，队列长度持续增长，形成积压。
- **OB-014** → **OB-041**: 线程池队列严重积压导致集群管理组件（CM）的心跳检测请求长时间无法得到处理，CM连续检测到DN心跳超时（OB-039），误判DN节点故障，触发集群状态切换。由于所有工作线程被业务慢查询占用，集群状态切换所需的关键内部命令（如cm_ctl切换命令）也无法执行，最终导致集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到告警，显示数据库集群状态为“不可用”。通过gs_ctl query命令查询主备状态失败，应用端报告所有数据库连接超时。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先尝试通过gsql连接数据库，发现连接建立缓慢，部分连接超时。登录数据库服务器，检查集群管理器状态。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state='active';"
```

```sql
top -H -p `head -1 /xxx/gaussdb/data/postmaster.pid`
```

**关键发现**: 1. cm_ctl query显示集群状态异常，主备角色信息无法正常获取。2. 通过仅存的几个gsql连接之一查询pg_stat_activity，发现大量state='active'的会话，其query列显示为复杂的多表关联查询，且query_start时间很早。3. top命令显示数据库进程的多个子线程CPU使用率很高。

**考虑的假设**: A1-RC-01, A3-RC-01, B4-RC-02
**排除的假设**: A1-RC-01：检查系统内存使用率（free -m）和数据库内存参数（shared_buffers, work_mem），未发现配置超限或突增。, A3-RC-01：检查网络连通性（ping, netstat）和CM日志，未发现网络分区或选主超时的相关错误。

### 根因确认 [T+20m]

深入分析线程池状态和慢查询。

**确认根因**: B4-RC-02
**证据**: 1. 查询线程池状态视图：`SELECT * FROM dbe_perf.threadpool_status;` 结果显示，所有工作组（group）的‘busy_thread_num’均等于‘max_thread_num’（32），且‘waiting_task_cnt’队列积压数百。这直接对应OB-015和OB-014。2. 结合pg_stat_activity的发现，确认这些被占用的线程正在执行来自同一批报表应用的复杂SQL，这些SQL缺少有效索引，执行时间超过10分钟。3. 检查CM日志（/xxx/cm/cm_server/log），发现大量“DN heartbeat timeout”记录（OB-039），时间点与线程池队列开始积压的时间吻合。CM的心跳检测请求因无法获取线程而超时，触发了集群状态异常。

### 修复措施

紧急终止部分慢查询以释放线程，恢复集群可用性，并优化问题SQL。

**修复操作**:

- 1. 使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state='active' AND application_name='ReportApp' AND query_start < now() - interval '10 min';` 终止长期运行的报表查询。
- 2. 线程释放后，观察cm_ctl query状态逐渐恢复正常，集群自动恢复可用。
- 3. 为报表查询涉及的表添加缺失的复合索引，优化SQL写法。
- 4. 考虑对报表任务设置statement_timeout，并评估调整thread_pool_attr配置。
