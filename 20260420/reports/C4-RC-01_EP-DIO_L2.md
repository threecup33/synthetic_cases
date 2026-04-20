# 新版本发布引发全表扫描，导致磁盘I/O等待率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-01** → **OB-001**: 业务应用发布新版本，其核心查询语句缺少必要的索引，导致大量并发查询从索引扫描退化为全表扫描，产生大量随机I/O请求。
- **OB-001** → **OB-031**: 大量并发全表扫描操作，需要从磁盘的不同位置随机读取大量数据页，远超存储设备的随机I/O处理能力（IOPS），导致平均读写延迟（await）显著上升。
- **OB-031** → **OB-028**: 存储读写延迟的持续升高，直接反映在操作系统层面为磁盘I/O等待时间（await）持续处于高位，表明I/O子系统已成为瓶颈，进程大量时间在等待I/O完成。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）告警，显示主库数据盘await持续超过100ms（正常<10ms）。同时，业务侧反馈多个核心应用查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

登录主库节点，首先使用iostat命令确认I/O等待情况，发现磁盘util接近100%，await高达150ms。初步怀疑是数据库内部大量I/O操作导致。

**观察到的现象**: OB-028, OB-018

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query, state FROM dbe_perf.session_statistics WHERE state='active';"
```

**关键发现**: iostat显示磁盘util 99%，await 150ms。gsql查询显示大量活跃会话在执行相似的SELECT语句。

**考虑的假设**: C4-RC-02, C4-RC-03, C4-RC-01
**排除的假设**: C4-RC-02: 检查pg_stat_bgwriter和最近checkpoint时间，未发现异常频繁的checkpoint。, C4-RC-03: 检查shared_buffers命中率（pg_stat_database），发现buffer命中率从平时的99%骤降至85%，但这是结果而非原因，需进一步定位低命中率的源头。

### 根因确认 [T+25m]

深入分析活跃会话的执行计划，发现大量查询在进行全表扫描（Seq Scan）。进一步与业务研发沟通，确认半小时前刚发布了一个新版本。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, query_start, query FROM dbe_perf.session_statistics WHERE state='active' AND query LIKE '%target_table%';"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM target_table WHERE biz_code = 'xxx';"
```

```sql
gsql -d postgres -c "\d+ target_table"
```

**确认根因**: C4-RC-01
**证据**: 1. 执行计划显示关键查询`SELECT * FROM target_table WHERE biz_code = ?`未使用索引，而是对超过1亿行的大表进行全表扫描。2. 表结构检查发现，新版本查询条件`biz_code`列上确实没有索引。3. 业务确认该查询在新版本中调用频率激增。这导致大量并发随机读I/O，压垮磁盘。

### 修复措施

立即在`biz_code`列上创建索引以缓解I/O压力，并优化应用查询逻辑。

**修复操作**:

- 在业务低峰期，使用gsql执行`CREATE INDEX CONCURRENTLY idx_target_table_biz_code ON target_table(biz_code);`
- 通知业务研发团队回滚有问题的版本或修复查询代码。
- 将索引创建规范加入发布检查清单，避免类似问题。
