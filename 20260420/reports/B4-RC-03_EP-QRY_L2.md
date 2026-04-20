# 长事务阻塞线程池导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_workers` = `64`
  - `max_connections` = `1000`
  - `statement_timeout` = `30min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-03** → **OB-014**: 长事务（如未提交的批量数据导入）持续占用数据库工作线程，导致线程池中可用于处理新查询请求的线程数量减少。新到达的查询请求因无可用线程而被迫进入等待队列，形成积压。
- **OB-014** → **OB-015**: 线程池队列积压意味着所有配置的工作线程（thread_pool_workers）都已被占用且处于活跃状态（active），无法再接受新的连接或查询请求，因此活跃线程数持续维持在配置上限。
- **OB-015** → **OB-004**: 当活跃线程数达到上限且队列积压时，新提交的查询请求无法立即获得执行资源，必须在队列中等待。这种排队等待时间直接叠加到查询的执行时间上，导致从客户端视角观察到的查询响应时间（RT）显著升高，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心服务的数据库查询平均响应时间（P99）从正常的50ms内飙升至5秒以上，大量请求超时，用户投诉页面加载缓慢。告警集中在主库节点。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查系统负载和活动会话。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state != 'idle' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE 'Worker%';"
```

```sql
gsql -d postgres -c "SHOW thread_pool_workers;"
```

**关键发现**: 1. 大量会话状态为‘active’。2. 发现数个运行时间超过1小时的会话，其SQL为批量INSERT操作。3. thread_wait_status显示几乎所有‘Worker’线程状态均为‘running’，且无空闲线程。4. thread_pool_workers配置为64。

**考虑的假设**: B4-RC-01, B4-RC-02, B4-RC-03
**排除的假设**: B4-RC-01 (线程池大小配置不足)：虽然活跃线程数达到上限，但历史监控显示64个线程在平时负载下充足，且当前并非所有连接都在执行复杂查询，排除静态配置不足。, B4-RC-02 (大量慢查询长期占用线程)：确实存在慢查询（长事务），但根本原因是这些事务‘长’而非单纯‘慢’，它们持有线程但不释放，导致资源被持续占用，因此归因于B4-RC-03更准确。

### 根因确认 [T+15m]

进一步分析线程池队列状态和长事务详情，确认根因。

**确认根因**: B4-RC-03
**证据**: 1. 查询线程池队列状态：`gsql -d postgres -c "SELECT sum(pending) FROM dbe_perf.thread_pool_status;"` 返回值为正，确认存在队列积压(OB-014)。2. 定位到具体长事务：`gsql -d postgres -c "SELECT pid, xact_start, now() - xact_start AS duration, query FROM dbe_perf.session WHERE state = 'active' AND now() - xact_start > interval '1 hour';"` 发现3个由数据导入脚本发起、已运行近2小时未提交的事务。这些事务持续占用工作线程，导致线程池资源耗尽，新查询排队等待。

### 修复措施

与开发团队确认后，终止阻塞的长事务，并优化批量操作逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止已确认的、长时间未提交的数据导入事务PID。
- 监控线程池状态，观察到‘Worker’线程逐渐释放，队列积压清空，新查询响应时间恢复正常。
- 与业务方制定规范：批量操作必须分批次提交，并设置合理的statement_timeout。
- 考虑对特定业务账号设置更短的 idle_in_transaction_session_timeout。
