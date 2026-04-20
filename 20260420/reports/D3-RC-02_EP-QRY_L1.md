# 业务高峰查询超时，根因为核心业务表被误删除

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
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
  - `statement_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-02** → **OB-005**: 一个关键的业务表在业务高峰前被运维人员误删除。当应用尝试对该表执行查询时，由于表对象不存在，数据库内部需要处理对象缺失的异常状态，并尝试获取相关系统目录的锁以确认对象状态，这个过程可能导致查询进程在内部等待锁或进行复杂的异常处理，从而长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-004**: 大量应用查询因等待不存在的表而长时间卡住，无法返回结果。这些查询持续占用数据库连接和线程资源，导致应用端感知的查询响应时间（从发送请求到收到响应）急剧升高，最终触发应用超时告警和用户投诉。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，监控系统触发大量应用查询超时告警。DBA收到用户投诉，称核心交易页面加载缓慢或报错。通过监控面板观察到数据库整体查询响应时间（P99）从平时的50ms飙升至超过30秒。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql连接数据库，检查当前活动会话。发现大量会话状态为‘active’，但执行时间（query_start）已远超正常范围，且查询语句都涉及同一张核心业务表‘t_order’。尝试手动执行一个简单查询（SELECT count(*) FROM t_order;），该命令也长时间挂起，无返回结果。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND query LIKE '%t_order%' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT count(*) FROM t_order;"
```

**关键发现**: 发现超过50个会话正在执行对‘t_order’表的查询，且执行时间均已超过20秒，状态为‘active’。手动执行的count查询也卡住。初步怀疑是表锁或资源争抢。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞)：检查pg_locks视图，未发现对t_order表上存在长时间的AccessExclusiveLock或ShareLock。, B3-RC-01 (长事务未及时提交持锁)：检查长时间运行的事务（SELECT * FROM pg_stat_activity WHERE state='idle in transaction'），未发现持有该表锁的闲置事务。

### 根因确认 [T+15m]

排除锁争抢后，DBA怀疑表本身可能有问题。尝试检查表定义，发现命令报错，提示表不存在。进一步查询系统目录确认。

**确认根因**: D3-RC-02
**证据**: 执行命令 `gsql -d postgres -p 5432 -c "\d t_order"` 返回错误 'relation "t_order" does not exist'。执行 `SELECT schemaname, tablename FROM pg_tables WHERE tablename = 't_order';` 返回空结果。确认表‘t_order’已在数据库中被删除。与运维团队核实，确认在凌晨的维护窗口中，一个自动化脚本因路径错误误删了生产环境的‘t_order’表，而非测试环境。

### 修复措施

立即终止所有卡住的查询会话，避免资源持续占用。从最近的物理备份中恢复‘t_order’表。恢复后，应用查询立即恢复正常。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%t_order%' AND state='active';` 终止相关会话。
- 使用gs_restore工具，从昨日凌晨的gs_basebackup全量备份中，仅恢复‘t_order’表的结构和数据。
- 通知应用团队验证业务功能。
- 修订运维自动化脚本，增加环境检查和确认环节，防止误操作。
