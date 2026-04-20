# 应用连接池配置不当导致线程池队列积压，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_attr` = `'100, 100'`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-04** → **OB-014**: 线程池配置的线程数（thread_pool_attr）为固定值（如100），而应用端建立的并发连接数（如150）超过了此容量。超出的连接请求无法立即分配到工作线程，只能进入等待队列，导致队列积压。
- **OB-014** → **OB-004**: 由于线程池队列积压，新到达的查询请求必须在队列中等待，直到有工作线程空闲。这个等待时间被计入查询响应时间，导致原本毫秒级完成的简单查询，响应时间异常升高至数秒甚至数十秒。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心服务的数据库查询响应时间（P99）从平时的50ms左右突然飙升至5秒以上，大量用户投诉页面加载超时。告警集中在主库节点。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查系统负载和会话状态，排除明显的锁等待和慢SQL。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state != 'idle' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT count(*) as active_conns FROM dbe_perf.session_stat WHERE state != 'idle';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为‘active’，但执行的SQL都很简单（如根据主键查询）。等待事件中未发现明显的锁等待。活跃连接数高达150个。CPU使用率（约60%）和磁盘I/O均正常，未达到瓶颈。

**考虑的假设**: B1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01（缺少索引）：因为慢查询是简单的点查，且执行计划正常。, B2-RC-01（锁等待）：wait_events视图中未显示显著的锁等待事件。

### 根因确认 [T+15m]

考虑到活跃连接数很高，但系统资源未耗尽，怀疑是线程池调度问题。进一步检查线程池状态和配置。

**确认根因**: B4-RC-04
**证据**: 1. 查询线程池状态视图 `dbe_perf.threadpool_status`，显示 `waiting_task_cnt`（等待任务数）持续在50以上，`pooler_active_conn_cnt`（活跃连接数）为150。
2. 检查数据库参数 `gs_guc check -N all -I all -c "thread_pool_attr"`，显示配置为 `'100,100'`，即线程池总线程数为100。
3. 对比发现，活跃连接数（150）超过了线程池线程数（100），超出的50个连接对应的查询请求必须在队列中等待。
4. 与应用团队确认，其应用连接池的`maximumPoolSize`参数近期被错误调高，导致瞬间建立了过多数据库连接。

### 修复措施

临时扩容线程池并修正应用配置。

**修复操作**:

- 1. 紧急调整线程池参数（需重启生效，评估后执行）：`gs_guc set -N all -I all -c "thread_pool_attr='150,150'"` 并重启主库。
- 2. 联系应用团队，立即将其应用连接池的 `maximumPoolSize` 参数从150调整回合理的80，并重启应用。
- 3. 建立监控，对 `dbe_perf.threadpool_status` 中的 `waiting_task_cnt` 设置告警阈值。
