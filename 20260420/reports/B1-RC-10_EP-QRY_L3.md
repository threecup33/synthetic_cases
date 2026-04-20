# 应用连接池配置不当导致高并发查询资源争抢与响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `5000`
  - `thread_pool_attr` = `'16,128'`
  - `shared_buffers` = `8GB`
  - `work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-10** → **OB-015**: 应用端连接池配置不当，瞬间创建大量数据库连接，超过了数据库线程池的最大线程数（max_thread_num），导致活跃线程数达到上限。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的查询请求无法立即分配到工作线程，只能进入线程池的等待队列，导致队列长度不断增长，出现积压。
- **OB-014** → **OB-005**: 队列中的查询请求需要等待工作线程释放，即使被调度执行，也可能因为CPU和I/O资源被大量并发查询争抢，导致执行缓慢，长时间处于running状态而无实质进展。
- **OB-005** → **OB-028**: 大量并发查询同时执行，产生密集的随机I/O请求（如索引扫描、数据页读取），远超磁盘的IOPS处理能力，导致I/O请求在存储层排队，磁盘await时间持续升高。
- **OB-028** → **OB-004**: 高I/O等待时间直接导致每个查询的物理读操作变慢，查询的整体响应时间因此异常升高，最终触发应用超时和用户投诉。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA通过gsql连接到数据库，对慢查询日志中记录的典型慢SQL执行`EXPLAIN (ANALYZE, BUFFERS)`，发现其执行计划使用了高效的索引扫描（Index Scan），而非全表扫描（Seq Scan）。同时查询`dbe_perf.statement`视图，确认这些SQL的历史执行计划稳定，未发生突变。因此排除缺少索引导致性能退化的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警及业务部门投诉，称核心交易系统的多个查询接口响应时间从平时的毫秒级飙升至数秒甚至数十秒，部分请求超时失败。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration desc LIMIT 10;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/stat | cut -d' ' -f4`
```

**关键发现**: 发现数据库存在大量（超过200个）状态为‘active’的会话，且许多查询的持续时间（duration）很长。操作系统层面显示数据库进程的多个子线程CPU使用率很高，load average达到32（服务器为16核）。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-01 (通过执行计划分析排除)

### 根因确认 [T+20m]

DBA深入分析线程池状态和连接来源，定位根本原因。

**确认根因**: B1-RC-10
**证据**: 1. 查询线程池状态：`gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"`，结果显示‘reserved_threads’已达到配置上限128，‘waiting_tasks’队列积压数百。
2. 检查连接来源：`gsql -d postgres -c "SELECT client_addr, application_name, count(*) FROM pg_stat_activity GROUP BY 1,2 ORDER BY 3 DESC LIMIT 5;"`，发现超过80%的连接来自同一个应用服务器IP，且application_name相同。
3. 与应用团队核实，确认该应用在近期发布中错误地将数据库连接池的最大连接数从50调整为500，且未设置合理的等待超时，导致业务高峰时瞬间建立大量连接，压垮数据库线程池。同时，高并发查询导致磁盘I/O等待飙升（通过`iostat -x 1`确认await持续>100ms）。因果链完整：连接数过高 -> 线程池满 -> 查询排队 -> I/O争抢 -> 响应时间升高。

### 修复措施

临时限流并修正应用配置。

**修复操作**:

- 1. 紧急联系应用团队，回滚或热更新应用配置，将数据库连接池最大连接数恢复至合理范围（如50），并设置连接获取超时。
- 2. 在数据库端，通过`pg_terminate_backend`终止部分来自问题应用IP的空闲或长耗时会话，快速缓解线程池压力。
- 3. 建议后续优化：评估并适当调整`thread_pool_attr`参数；对应用进行连接池使用规范培训；加强数据库连接数监控告警。
