# 大批量更新阻塞业务查询导致响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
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
  - `max_connections` = `1000`
  - `lockwait_timeout` = `20min`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 应用执行一个未分批的大批量UPDATE语句（例如：UPDATE large_table SET status = 'processed' WHERE create_time < '2024-01-01'），该语句需要获取目标数据行的RowExclusiveLock。由于更新行数巨大（数百万），锁获取过程耗时很长，在此期间，其他试图访问相同数据行的并发事务（即使是SELECT）会被阻塞，形成锁等待队列。
- **OB-010** → **OB-004**: 大量并发查询（包括业务关键查询）因等待RowExclusiveLock而被阻塞在锁等待队列中。这些查询的等待时间被计入其总执行时间，导致从应用视角观察到的查询响应时间（RT）从正常的毫秒级飙升至数秒甚至数十秒，触发应用超时告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务应用的多个查询接口平均响应时间（RT）从平日的50ms左右突然升高至5秒以上，部分请求超时。告警时间点与一个后台数据清理任务计划执行时间吻合。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql连接数据库，检查当前活动会话和锁等待情况。

**观察到的现象**: OB-010, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT datname, pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT w.query as waiting_query, w.pid as waiting_pid, w.usename as waiting_user, l.query as locking_query, l.pid as locking_pid, l.usename as locking_user, l.mode as lock_mode, l.granted FROM dbe_perf.waiting_locks wl JOIN dbe_perf.locks l ON wl.lockid = l.lockid JOIN pg_stat_activity w ON wl.pid = w.pid JOIN pg_stat_activity l ON l.pid = l.pid WHERE NOT l.granted;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT relation::regclass, mode, granted, count(*) FROM pg_locks WHERE relation IS NOT NULL GROUP BY relation, mode, granted ORDER BY count DESC;"
```

**关键发现**: 发现大量会话处于‘active’状态，但实际执行时间远长于平时。锁查询显示，一个来自‘data_cleanup_app’的UPDATE会话持有了大量‘RowExclusiveLock’（granted为t），而数十个来自业务应用的SELECT会话正在等待‘AccessShareLock’（granted为f），且等待对象与UPDATE语句涉及的表相同。UPDATE语句为：UPDATE order_log SET archive_flag = 'Y' WHERE create_time < '2023-06-01'。

**考虑的假设**: B1-RC-01, B3-RC-01, B3-RC-04
**排除的假设**: B1-RC-01：检查该UPDATE语句的执行计划（EXPLAIN ANALYZE），发现其使用了索引扫描（create_time索引），并非全表扫描，排除索引缺失问题。, B3-RC-01：检查持有锁的UPDATE事务（通过pg_stat_activity.query_start），其已运行约3分钟，虽不算极长，但锁等待已产生。进一步检查，未发现其他明显‘idle in transaction’的长事务。

### 根因确认 [T+15m]

DBA进一步分析UPDATE语句的影响范围和执行方式。

**确认根因**: B3-RC-04
**证据**: 1. 执行 `SELECT count(*) FROM order_log WHERE create_time < '2023-06-01';`，确认该UPDATE语句将影响约850万行数据。
2. 与应用开发人员确认，该数据清理任务被设计为一次性执行，未采用分批提交（如使用LIMIT子句或游标循环）。
3. 在锁等待视图中，观察到随着UPDATE进程逐行（或逐页）获取和释放锁，新的业务查询不断加入等待队列，形成持续性的锁竞争风暴。这正是‘大批量更新未分批执行’的典型特征：单事务锁范围大、持有时间长，与高并发查询环境不兼容。

### 修复措施

立即终止当前大批量UPDATE任务，并制定分批执行方案。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止正在执行大批量UPDATE的会话进程，立即解除锁阻塞。
- 与开发团队协作，将数据清理脚本重写为分批提交模式，例如使用 `DO $$ DECLARE batch_size INT := 10000; affected INT; BEGIN LOOP UPDATE order_log SET archive_flag = 'Y' WHERE create_time < '2023-06-01' AND archive_flag = 'N' LIMIT batch_size; GET DIAGNOSTICS affected = ROW_COUNT; COMMIT; EXIT WHEN affected = 0; PERFORM pg_sleep(0.1); -- 短暂间隔，释放锁资源 END LOOP; END $$;`。
- 建议将此类大批量后台任务安排在业务低峰期执行，并严格审核其执行策略。
