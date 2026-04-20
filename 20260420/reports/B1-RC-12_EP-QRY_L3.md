# 因Hint失效导致关键订单查询全表扫描引发的性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-12_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-12 — Hint或Plan guide失效 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-12 | RC | Hint或Plan guide失效 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-12** → **OB-001**: 查询语句中用于强制使用索引的Hint（/*+ indexscan(tbl idx_name) */）因语法错误或索引名变更而失效，导致优化器忽略Hint，选择了全表扫描的执行计划。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘读取大量数据页，产生大量随机I/O，导致磁盘I/O等待时间（await）显著升高。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于D状态，CPU空闲时间减少。同时，全表扫描本身也需要CPU进行数据解析和过滤，在并发查询下，CPU使用率被推高。
- **OB-016** → **OB-017**: 高CPU使用率导致进程排队等待CPU时间片，系统负载平均值（load average）因此上升并超过CPU核心数。
- **OB-017** → **OB-004**: 高系统负载和CPU争抢导致所有查询（包括目标查询）的CPU处理时间延长，同时I/O等待进一步加剧，最终表现为查询响应时间异常升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001
- 排除证据: 通过 gsql 连接数据库，检查目标表 `t_order` 的索引：`\d+ t_order`。发现表上存在 `idx_order_time` 和 `idx_order_customer` 等多个索引。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 分析慢查询，发现执行计划中确实列出了可用的索引，但优化器未选择使用，初步排除索引缺失问题。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，核心订单查询接口平均响应时间从平时的50ms飙升至5秒以上，大量应用请求超时，用户开始投诉。DBA通过监控大盘观察到数据库实例的QPS（每秒查询量）无明显变化，但平均查询时延曲线出现陡增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql查看当前活跃会话和资源使用情况。发现系统负载和CPU使用率异常高，同时磁盘I/O等待明显。初步怀疑是某个慢查询或资源争抢导致。

**观察到的现象**: OB-016, OB-017, OB-028, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/task/ | awk '{print $2}'`
```

```sql
iostat -x 1 5
```

**关键发现**: 发现大量活跃会话在执行同一条订单查询语句，状态为‘active’，等待事件多为‘DataFileRead’。top显示gaussdb进程CPU使用率95%，iostat显示数据盘await持续在100ms以上。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-10
**排除的假设**: B1-RC-04: work_mem配置为64MB，对于该查询的排序操作足够，且未观察到temp files生成。, B1-RC-10: 当前活跃连接数约300，远未达到max_connections上限，且线程池监控未显示队列积压。

### 根因确认 [T+20m]

抓取一个典型慢查询的详细执行计划进行分析。发现计划中出现了全表扫描，这与开发声称的‘该查询使用了索引Hint’不符。进一步检查应用程序最近发布的SQL脚本，发现了问题。

**确认根因**: B1-RC-12
**证据**: 1. 执行 `EXPLAIN (VERBOSE) SELECT /*+ indexscan(t_order idx_order_time) */ * FROM t_order WHERE order_time > '2024-10-20' AND customer_id = 1001;`，输出显示实际执行计划为 `Seq Scan on public.t_order`，Hint被忽略。
2. 检查表结构 `\d+ t_order`，确认索引 `idx_order_time` 存在且有效。
3. 与开发核对后发现，最近一次代码上线，误将Hint中的索引名从 `idx_order_time` 改为了 `idx_order_time_`（多了一个下划线），导致Hint因索引名错误而失效。优化器在未收到有效Hint引导的情况下，基于陈旧的统计信息（该表刚经历一次历史数据归档，数据分布已变）错误地选择了全表扫描。

### 修复措施

紧急修复应用程序中的SQL Hint，并手动更新表统计信息以帮助优化器做出正确判断。

**修复操作**:

- 1. 联系应用团队立即回滚或修复包含错误Hint的代码版本。
- 2. 在数据库端，对 `t_order` 表执行 `ANALYZE VERBOSE t_order;` 更新统计信息。
- 3. 作为临时措施，使用 `SET enable_seqscan = off;` 在会话级别禁用全表扫描（仅用于验证），确认查询恢复使用索引且性能正常后，等待应用修复生效。
- 4. 建议建立SQL上线前执行计划审核流程，避免Hint错误再次发生。
