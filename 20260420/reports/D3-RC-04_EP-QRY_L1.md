# 批量导入因唯一键冲突导致语句Hang及查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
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
  - `lock_timeout` = `0`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-04** → **OB-005**: 批量INSERT语句中部分数据违反表上的唯一键约束，导致该语句在等待一个永远不会被授予的锁（AccessExclusiveLock on index），从而长时间处于running状态但无实际进展。
- **OB-005** → **OB-004**: 由于该批量INSERT语句长时间卡住，应用端设置的查询超时被触发，导致应用层感知到该查询的响应时间异常升高并超时。

## 诊断过程

### 告警触发 [T+0m]

应用运维报告，一个定期的批量数据导入任务（INSERT INTO ... SELECT ...）执行时间从平时的5分钟飙升至超过30分钟仍未完成，应用连接池报出大量查询超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先检查当前活动会话状态。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM dbe_perf.session WHERE state = 'active' AND query LIKE '%INSERT%';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, relation::regclass, mode, granted, pid, pg_blocking_pids(pid) FROM pg_locks WHERE pid = <卡住的PID>;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -p 5432 -c "\d+ target_table_name"
```

**关键发现**: 发现一个INSERT会话状态为'active'，但已运行超过30分钟。其等待事件为'Lock'，等待事件类型为'Lock'。进一步查询该会话持有的锁，发现它在等待一个`AccessExclusiveLock`锁，且该锁未被授予。检查目标表结构，确认其上存在一个唯一索引。

**考虑的假设**: B2-RC-01, B3-RC-01, D3-RC-04
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞)：检查pg_locks未发现该会话在等待任何行级锁（tuple）。, B3-RC-01 (长事务未及时提交持锁)：检查所有长事务，未发现持有冲突锁的长时间未提交事务。

### 根因确认 [T+25m]

怀疑是唯一键冲突导致INSERT在尝试插入重复键值时，需要获取索引上的排他锁来检查/插入索引项，但可能与其他后台进程（如autovacuum）或自身产生冲突，导致等待。通过分析源数据和手动测试部分数据确认冲突。

**确认根因**: D3-RC-04
**证据**: 1. 执行`gsql -d postgres -p 5432 -c 'EXPLAIN (VERBOSE) INSERT INTO target_table SELECT * FROM source_table WHERE ...;'` 分析执行计划，确认涉及唯一索引。2. 抽样执行源查询中部分数据的手动INSERT，立即返回错误：`ERROR: duplicate key value violates unique constraint \"target_table_uniq_idx\"`。确认批量导入的源数据中存在违反目标表唯一键约束的记录。

### 修复措施

终止卡住的INSERT会话，清理冲突数据后重新执行导入，并建议应用在导入前进行数据去重或使用ON CONFLICT子句。

**修复操作**:

- gsql -d postgres -p 5432 -c "SELECT pg_terminate_backend(<卡住的PID>);"
- 在源数据端执行去重操作：`INSERT INTO target_table SELECT DISTINCT * FROM source_table WHERE ... ON CONFLICT (unique_column) DO NOTHING;`
- 建议开发修改批量导入逻辑，加入冲突处理机制。
