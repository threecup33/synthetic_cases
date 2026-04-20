# 业务高峰期创建索引引发锁竞争导致线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `lock_timeout` = `120s`
  - `thread_pool_attr` = `'16,2,0'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 运维人员在业务高峰期对核心表执行CREATE INDEX CONCURRENTLY，该操作在构建索引的最终阶段需要短暂的AccessExclusiveLock。同时，大量并发的DML（UPDATE/DELETE）事务需要获取RowExclusiveLock，与DDL的AccessExclusiveLock产生冲突，导致锁等待队列形成。
- **OB-010** → **OB-012**: 由于AccessExclusiveLock是最高级别的锁，它阻塞了所有试图获取RowExclusiveLock的DML事务。这些DML事务的锁等待时间持续累积，最终超过了数据库配置的lock_timeout（默认120秒），导致事务被强制中止并回滚。
- **OB-012** → **OB-005**: 大量DML事务因锁等待超时而被中止，但新的业务请求仍在持续涌入。这些新请求在获取到RowExclusiveLock之前，同样需要等待DDL操作释放AccessExclusiveLock，因此在pg_stat_activity视图中表现为长时间处于‘active’状态且无进展。
- **OB-005** → **OB-015**: 每个长时间running的查询都会占用一个数据库服务线程。由于大量查询被阻塞在锁等待上，无法快速完成并释放线程，导致活跃线程数迅速达到max_connections配置的上限。
- **OB-015** → **OB-014**: 当活跃线程数达到max_connections上限后，新的客户端连接请求无法立即获得服务线程，只能进入线程池的等待队列，从而产生线程池队列积压现象，外部表现为应用端连接超时或连接被拒绝的告警。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-005
- 排除证据: DBA通过gsql连接数据库，查询dbe_perf.wait_events视图，发现大量等待事件为‘relation extension lock’和‘transactionid lock’，但未发现大量‘tuple lock’等待。进一步查询SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state NOT IN ('idle') ORDER BY query_start; 未发现存在运行时间极长（如数小时）的DML事务。同时检查pg_stat_activity中的backend_xid和backend_xmin字段，未发现大量未提交的旧事务。这些证据排除了长事务持锁导致阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池可用连接数骤降，大量应用日志报错“连接超时”或“无法获取数据库连接”。通过gsql尝试连接数据库，响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录到主库节点，首先检查数据库整体状态和资源使用情况。

**观察到的现象**: OB-015, OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state NOT IN ('idle');"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM pg_stat_activity WHERE state NOT IN ('idle') ORDER BY query_start;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. 活跃连接数已达999，接近max_connections(1000)上限。2. 等待事件排名第一的是‘Lock’，子事件多为‘relation extension lock’。3. pg_stat_activity显示大量UPDATE/DELETE语句状态为‘active’，但已运行超过100秒，且wait_event_type为‘Lock’。4. CPU使用率正常，未达到瓶颈。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01 (理由见red_herrings部分)

### 根因确认 [T+15m]

在排除长事务假设后，进一步分析锁等待的详细情况，定位具体的阻塞源。

**确认根因**: B3-RC-02
**证据**: 执行命令：gsql -d postgres -c "SELECT pg_blocking_pids(pid), pid, query FROM pg_stat_activity WHERE wait_event_type = 'Lock';" 发现几乎所有被阻塞的DML事务都在等待同一个PID（例如pid 8848）。查询该PID的信息：gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE pid = 8848;" 结果显示该进程正在执行一条 CREATE INDEX CONCURRENTLY ON t_order (create_time); 语句。结合pg_locks视图确认该DDL操作在索引构建的最终提交阶段持有目标表t_order的AccessExclusiveLock。这正是阻塞所有并发DML（需要RowExclusiveLock）的根本原因。同时检查日志，发现大量 lock_timeout 报错。

### 修复措施

1. 立即评估：该CREATE INDEX CONCURRENTLY操作已进入最后阶段，强行终止会导致索引创建失败且回滚耗时。根据剩余进度（可通过pg_stat_progress_create_index估算）决定等待其完成。2. 临时缓解：通过管理连接，谨慎终止部分非核心且被阻塞的DML会话，释放部分线程，缓解队列压力。3. 根本解决：与运维团队制定规范，禁止在业务高峰期对核心表执行DDL操作。将此类操作安排在维护窗口进行。4. 优化：考虑调整lock_timeout为更合理的值，并加强DDL操作的审批与执行前检查流程。

**修复操作**:

- 监控CREATE INDEX进程直至其自动完成（约3分钟后完成，锁释放）
- 业务连接池压力逐渐恢复正常
- 更新运维SOP，明确DDL执行时间窗口
