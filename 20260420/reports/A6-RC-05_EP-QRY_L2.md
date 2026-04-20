# 线程池配置不足导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2, (nobind)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-05** → **OB-015**: 线程池大小（thread_pool_attr）配置过低，而业务并发连接数（max_connections）远超线程池容量。当并发请求数超过线程池最大工作线程数时，所有可用线程均被占用，导致活跃线程数达到配置上限。
- **OB-015** → **OB-014**: 所有工作线程被占用后，新到达的客户端连接请求无法立即分配到工作线程进行处理，只能进入线程池的等待队列排队，导致队列长度持续增长，形成积压。
- **OB-014** → **OB-004**: 新查询请求在队列中长时间等待，直到有工作线程完成当前任务并空闲出来。这个等待时间被计入查询总响应时间，导致从应用视角看，查询响应时间（包括排队等待时间）异常升高，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个服务的数据库查询响应时间（P99）从正常的几十毫秒飙升至数秒，大量请求超时失败。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体状态和活跃会话。

**观察到的现象**: OB-015, OB-014

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_attr;"
```

```sql
gsql -d postgres -c "SHOW max_connections;"
```

**关键发现**: 发现大量会话状态为‘active’，但通过thread_wait_status视图观察到，许多会话的wait_status为‘thread pool queue’，表示正在队列中等待。thread_pool_attr配置为‘16,2,(nobind)’，即最大工作线程数为16，而max_connections为1000。活跃线程数已达到16的上限。

**考虑的假设**: B1-RC-10, C1-RC-02
**排除的假设**: B1-RC-10 (连接数过高致资源争抢)：虽然连接数高，但检查pg_stat_activity发现大部分查询本身并不复杂，且系统CPU使用率（OB-016）和load average（OB-017）并未达到危险水平，排除了单纯CPU争抢。C1-RC-02 (高并发短查询CPU争抢)：同样，CPU指标未达瓶颈，且问题核心现象是查询在排队而非执行慢。

### 根因确认 [T+15m]

结合配置与现象，确认根因是线程池容量配置严重不足。

**确认根因**: A6-RC-05
**证据**: 1. 配置证据：thread_pool_attr显示最大工作线程数仅为16，而业务高峰并发请求数远超此值。2. 实时状态证据：dbe_perf.thread_wait_status显示大量会话等待原因为‘thread pool queue’。3. 排除性证据：系统CPU、内存、I/O资源均未饱和，说明瓶颈不在硬件资源，而在任务调度机制。三者结合，确认为线程池耗尽导致新请求无法被及时处理。

### 修复措施

动态调整线程池配置以缓解问题，并规划长期优化。

**修复操作**:

- 使用gs_guc reload动态调整线程池大小：`gs_guc reload -Z datanode -N all -I all -c "thread_pool_attr='64,4,(nobind)'"`。
- 调整后，监控线程池队列长度（OB-014）迅速下降，查询响应时间（OB-004）逐步恢复正常。
- 后续与开发团队沟通，评估业务真实并发需求，并考虑引入连接池、优化查询以减少不必要的数据库连接。
