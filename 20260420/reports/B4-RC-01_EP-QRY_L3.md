# 线程池配置不足导致业务高峰期查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-01** → **OB-014**: 线程池最大线程数（thread_pool_size）配置过低，当并发连接请求超过线程池容量时，新请求无法立即获得线程执行，只能进入等待队列，导致队列积压。
- **OB-014** → **OB-015**: 由于线程池队列积压，所有可用的线程（数量等于thread_pool_size）都被已分配的任务长时间占用，处于活跃（active）状态，无法释放以处理队列中的新请求，因此活跃线程数持续处于配置上限。
- **OB-015** → **OB-005**: 队列中的新查询请求因无法分配到执行线程而长时间处于等待状态，在pg_stat_activity中显示为‘active’但实际并未开始执行，表现为‘长时间running无进展’。
- **OB-005** → **OB-012**: 部分已获得线程并开始执行的查询，在运行过程中需要获取锁（如行锁、表锁），但持有锁的事务可能正排在队列中等待线程（OB-005），导致锁无法释放。等待锁的查询因等待时间超过lock_timeout参数设置而报错或超时。
- **OB-012** → **OB-004**: 大量查询因锁等待超时而失败或重试，同时大量查询在队列中等待线程，整体上导致应用端感知到的查询响应时间（包括执行时间和等待时间）显著升高，触发应用超时告警。

## 误导假设

### 假设 1: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: 通过查询dbe_perf.session_history或实时查看pg_stat_activity，发现大量处于‘active’状态的会话其query_start时间很近，且查询语句本身并不复杂（如简单点查）。进一步使用`select pid, state, query from pg_stat_activity where state='active' order by query_start;`观察，并未发现执行时间异常长的慢查询语句。同时，检查`dbe_perf.statement`视图，近期并未出现执行时间突增的SQL模板。因此，不是少数慢查询长期占用线程，而是大量正常查询因线程不足而排队。

## 诊断过程

### 告警触发 [T+0m]

上午10:05业务高峰时段，监控平台触发大量应用SQL超时告警，应用日志显示连接到GaussDB集群的多个服务出现数据库响应时间异常升高，部分简单查询耗时从平时的毫秒级升至数十秒甚至超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录集群CN节点，检查集群状态和基础资源。使用gsql连接数据库，查看当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "select count(*), state from pg_stat_activity where pid <> pg_backend_pid() group by state;"
```

```sql
gsql -d postgres -p 25308 -c "select * from pg_stat_activity where state='active' order by query_start limit 10;"
```

```sql
cm_ctl query -Cvid
```

```sql
top -n 1 -b | head -20
```

**关键发现**: 1. pg_stat_activity显示大量会话状态为‘active’，但观察其query_start时间，很多会话的启动时间非常接近，且执行语句简单。2. cm_ctl显示所有DN节点状态正常，无节点下线。3. 系统load average略高但CPU使用率未饱和（约70%）。初步怀疑是锁竞争或线程资源问题。

**考虑的假设**: B4-RC-02, B3-RC-01
**排除的假设**: B3-RC-01（长事务未提交持锁）被排除，因为查询pg_stat_activity和pg_xact未发现运行时间极长的事务。

### 根因确认 [T+15m]

深入分析线程池状态。检查线程池配置和当前队列情况，并与业务并发量进行对比。

**确认根因**: B4-RC-01
**证据**: 1. 执行 `gsql -d postgres -p 25308 -c "show thread_pool_size;"` 结果显示为64。2. 查询线程池状态视图：`gsql -d postgres -p 25308 -c "select * from dbe_perf.threadpool_status;"`，发现‘waiting_task_cnt’队列长度持续在100以上，而‘pooler_num’为64且全部处于‘busy’状态。3. 对比业务监控，此时应用建立的数据库连接数约为300，远大于线程数64。证据表明，线程池大小（64）配置不足，无法承载业务高峰约300的并发请求，导致请求在队列中积压（OB-014），进而引发连锁反应。

### 修复措施

临时扩容线程池并制定长期优化方案。

**修复操作**:

- 在业务低峰期，通过gsql执行 `alter system set thread_pool_size to 256;` 动态调整线程池大小（需重启CN生效，但GaussDB 6.0支持部分参数动态加载，thread_pool_size需重启）。
- 选择维护窗口，滚动重启CN节点使新配置生效。
- 后续联合业务侧评估合理并发度，并设置连接池（如HikariCP）的最大连接数，确保应用连接数不超过（thread_pool_size * CN节点数）的一定比例（如80%）。
