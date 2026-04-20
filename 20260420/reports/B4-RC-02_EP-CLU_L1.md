# 慢查询耗尽线程池导致GaussDB集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `'16, 256, (nobind)'`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个复杂分析查询（如多表关联、大表聚合）因缺少索引或统计信息滞后而执行缓慢，每个查询长时间占用一个工作线程，导致活跃线程数迅速达到线程池配置的上限。
- **OB-015** → **OB-041**: 当所有工作线程都被慢查询占用后，集群管理器（CM）的心跳检测、状态同步等内部管理任务无法获取到线程资源来执行，导致CM误判集群节点状态异常，进而触发集群进入不可用状态以保护数据一致性。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到告警，显示GaussDB集群状态为不可用（Degraded）。业务应用反馈所有数据库连接均失败，返回连接超时错误。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到集群管理节点，使用cm_ctl检查集群状态。发现所有CN节点状态正常，但多个DN节点被标记为不可用。尝试通过gsql连接其中一个CN节点，连接建立缓慢，执行简单查询也超时。

**观察到的现象**: OB-041, OB-042

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -h cn1 -p 25308 -d postgres -U dbadmin -c 'SELECT 1;'
```

**关键发现**: cm_ctl显示集群状态为“Degraded”，部分DN节点状态为“Unknown”。gsql连接CN后，执行SELECT 1命令长时间无响应，最终超时。

**考虑的假设**: A1-RC-01, A4-RC-03
**排除的假设**: A1-RC-01 (DN内存突增)：通过OS命令检查DN节点内存使用率，均在正常范围内，未触发OOM。, A4-RC-03 (CN与DN网络中断)：在CN节点上ping DN节点IP，网络连通性正常，排除基础网络问题。

### 排查过程 [T+15m]

由于无法通过业务CN连接，直接登录到报告状态为“Primary”的DN节点主机。通过gsql以本地模式连接该DN，检查数据库内部状态。发现大量活跃会话，且执行时间都很长。进一步检查线程池状态。

**观察到的现象**: OB-005, OB-015, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 15400 -U dbadmin -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 15400 -U dbadmin -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -p 15400 -U dbadmin -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. pg_stat_activity显示大量‘active’状态的会话。2. dbe_perf.thread_wait_status显示‘thread pool worker’类型的线程全部处于‘BUSY’状态，且‘idle worker count’为0。3. 排名前10的活跃查询均为来自BI系统的复杂报表查询，已运行超过30分钟，涉及大表的全表扫描和哈希连接。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01 (线程池配置不足)：检查参数thread_pool_attr配置为‘16,256’，即16个线程组，每组256个任务队列长度。在历史负载下该配置充足，排除静态配置不足。

### 根因确认 [T+25m]

分析长时间运行的查询语句。发现这些查询访问的几个核心业务表自上周数据归档后未进行analyze，导致统计信息严重滞后，优化器产生了低效的执行计划（全表扫描+嵌套循环）。这些低效查询每个都长时间占用一个工作线程，耗尽了所有线程资源。

**确认根因**: B4-RC-02
**证据**: 1. 通过`SELECT schemaname, tablename, last_analyze, last_autoanalyze FROM pg_stat_all_tables WHERE schemaname='public' AND tablename IN ('tbl_order', 'tbl_detail');` 确认关键表超过7天未分析。2. 通过`EXPLAIN (ANALYZE, BUFFERS) ...` 对一条典型慢查询进行分析，确认其执行计划包含Seq Scan且实际行数估算偏差巨大。3. 线程池监控视图持续显示无空闲工作线程，与慢查询数量和执行时间吻合。

### 修复措施

采取紧急恢复和根本解决措施。

**修复操作**:

- 紧急措施：在DN节点上，使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name LIKE '%BI_Report%' AND state='active' AND now()-query_start > interval '5 minutes';` 终止部分长期运行的BI查询，释放线程池资源。
- 集群恢复：线程释放后，CM自动检测到节点恢复，集群状态在几分钟内自动恢复为‘Normal’。
- 根本解决：1. 对滞后统计信息的表执行`ANALYZE VERBOSE tbl_order, tbl_detail;`。2. 优化相关查询，对常用过滤条件字段添加索引。3. 调整autoanalyze相关参数（autovacuum_analyze_threshold, autovacuum_analyze_scale_factor），并设置定时任务对核心表进行定期分析。4. 与业务团队协调，为耗时长的BI查询设置statement_timeout，并考虑使用物化视图。
