# 长事务阻塞线程池导致业务查询排队告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `'100, 100'`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用层存在未提交的长事务（如BEGIN后未COMMIT/ROLLBACK），导致事务在数据库内部持续活跃，拉高了事务平均持续时间。
- **OB-013** → **OB-015**: 长事务对应的会话连接会持续占用一个工作线程（worker thread），随着此类连接增多，活跃线程数逐渐达到线程池配置的上限。
- **OB-015** → **OB-004**: 当所有工作线程都被长事务占用后，新的查询请求无法立即获得线程资源执行，只能在队列中等待，导致查询响应时间显著升高。
- **OB-004** → **OB-005**: 由于线程资源被长事务长期占用，队列中的新查询长时间处于等待分配线程的状态，在pg_stat_activity中表现为长时间running但无实际进展。
- **OB-005** → **OB-014**: 大量新查询因无法获取线程而持续排队，导致线程池的等待队列长度不断增长，形成积压。监控系统检测到队列长度超过阈值，触发告警。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: DBA检查了GaussDB配置文件（postgresql.conf），发现thread_pool_attr参数配置的线程池大小为100，与历史峰值负载（80个并发连接）相比有充足余量。同时，通过`gsql -c "show thread_pool_attr;"`确认配置已生效。因此，配置不足不是根本原因。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，提示数据库线程池队列积压，队列长度超过50。同时，业务侧反馈多个应用出现连接超时和查询响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体状态和线程池使用情况。

**观察到的现象**: OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state_change, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start ASC LIMIT 10;"
```

**关键发现**: 1. `global_threadpool_status`显示`waiting_task_cnt`（等待任务数）为58，`total_thread_num`为100，`idle_thread_num`为0，确认线程池已满且队列积压。2. `pg_stat_activity`显示有超过90个活跃会话，其中最早启动的几个会话`query_start`时间在2小时前，但`state_change`时间很近，且查询语句是简单的`BEGIN;`或`SELECT 1;`，状态为`active`。

**考虑的假设**: B4-RC-01, B4-RC-03
**排除的假设**: B4-RC-01：通过检查`thread_pool_attr`配置为100，远大于当前活跃连接数，排除配置不足。

### 根因确认 [T+20m]

DBA深入分析长时间活跃的会话，怀疑是长事务导致。进一步检查事务年龄和锁信息。

**确认根因**: B4-RC-03
**证据**: 执行命令`gsql -d postgres -c "SELECT pid, now() - xact_start AS xact_age, now() - query_start AS query_age, state, query FROM pg_stat_activity WHERE state='active' AND now() - xact_start > interval '1 hour' ORDER BY xact_start;"`，发现15个会话的事务开启时间（xact_start）超过2小时，但当前查询（query）非常简单或为空。这些会话持有事务但不执行有效SQL，持续占用工作线程。同时，`dbe_perf.session_stat`视图显示这些会话的`txn_time`异常高。确认根因为应用连接池配置不当或程序BUG，导致连接泄漏，形成了未提交的长事务，这些长事务永久占用了线程池资源。

### 修复措施

1. 紧急清理：通过`SELECT pg_terminate_backend(pid)`终止已确认的、由应用泄漏产生的长事务会话PID。2. 应用修复：通知应用团队检查连接池配置和代码逻辑，确保事务及时提交或回滚，修复连接泄漏问题。3. 预防监控：在数据库中增加对长事务的监控告警（`now() - xact_start > threshold`）。

**修复操作**:

- 使用gsql终止识别出的长事务后台PID。
- 与应用团队协同，修复导致连接和事务泄漏的程序代码。
- 配置数据库监控规则，对事务持续时间超过30分钟的活动会话进行告警。
