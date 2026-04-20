# 分布式 GaussDB 集群因慢查询耗尽线程池导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `thread_pool_attr` = `'16,2,(cn)'`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个并发执行的复杂查询（如多表关联、全表扫描）执行时间过长，持续占用线程池中的工作线程，导致活跃线程数长时间保持在配置上限。
- **OB-015** → **OB-014**: 由于所有工作线程均被慢查询占用，新的客户端连接请求无法立即获得处理线程，只能在线程池队列中等待，造成队列积压。
- **OB-014** → **OB-039**: 线程池队列积压导致集群管理（CM）组件发送给DN的心跳检测请求无法被及时处理，在DN端排队等待，连续多个心跳周期超时。
- **OB-039** → **OB-040**: CM组件连续检测到多个DN的心跳超时，根据集群仲裁规则，判定这些DN节点已下线，触发节点状态变更。
- **OB-040** → **OB-041**: 由于超过半数的DN被CM判定为下线，集群无法满足多数派存活的要求，CM将集群状态置为不可用（Unavailable），停止所有数据服务。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: 通过检查 `gs_guc check -N all -I all -c thread_pool_attr` 发现，线程池大小配置为 `'16,2,(cn)'`，对于当前业务负载的历史评估是充足的。同时，查看 `dbe_perf.thread_wait_status` 历史快照，在故障发生前数小时，活跃线程数并未持续处于高位，排除了因静态配置不足导致的问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产集群状态为“不可用”。业务应用大量报错，提示数据库连接失败。通过 `cm_ctl query -Cvid` 命令确认集群状态为 `Unavailable`。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群组件状态。使用 `cm_ctl query` 查看各节点状态，发现3个DN被标记为“Down”。检查DN日志（`/gaussdb/log/dn_*/pg_log/postgresql-*.log`），未发现进程崩溃或OOM记录。转而检查CN节点，因为CN是连接入口。登录其中一个CN，尝试连接数据库，发现连接极其缓慢，最终超时。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /gaussdb/log/dn_6001/pg_log/postgresql-*.log
```

```sql
gsql -d postgres -p 25308 -c '\q'
```

**关键发现**: 集群状态为Unavailable，多个DN被CM判定下线，但DN进程本身仍在运行。CN响应极慢。

**考虑的假设**: A1-RC-01, A1-RC-02, B4-RC-01
**排除的假设**: A1-RC-01: DN内存使用率监控显示正常，无突增。, A1-RC-02: 网络设备监控显示无丢包，DN间基础网络连通性测试正常。

### 排查过程 [T+15m]

聚焦CN节点。检查CN的系统资源，发现CPU使用率不高，但load average（`uptime`）远高于CPU核数。使用 `gsql` 连接本地管理端口，查询当前会话和线程状态。发现大量活跃查询运行时间极长，且线程池队列中有大量等待会话。同时注意到线程池活跃线程数已达上限。初步怀疑线程池配置不足或慢查询堆积。

**观察到的现象**: OB-015, OB-014, OB-017, OB-005

**执行的命令**:

```sql
uptime
```

```sql
gsql -d postgres -p 25308 -r -c "SELECT pid, query_start, state, query, application_name FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -r -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

**关键发现**: CN节点 load average 高达 40（8核CPU）。`dbe_perf.session_statistics` 显示数十个 `SELECT` 查询已运行超过30分钟，涉及多张大表的全表扫描和关联。`dbe_perf.thread_wait_status` 显示 `thread_pool_workers` 的 `total_num` 为16，`idle_num` 为0，`waiting_task_num`（队列长度）超过200。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01: 检查线程池配置 `thread_pool_attr` 为 '16,2,(cn)'，结合历史监控，在业务高峰时活跃线程数通常为10-12，配置应有冗余。故障发生前配置未变更。

### 根因确认 [T+25m]

深入分析慢查询。选取一个长期运行的查询，检查其执行计划。发现由于一张核心业务表的统计信息严重过期，优化器错误选择了嵌套循环连接和全表扫描，导致单个查询执行时间从毫秒级恶化到小时级。在业务高峰时段，多个此类查询并发执行，每个都长时间占用一个工作线程。

**执行的命令**:

```sql
gsql -d postgres -p 25308 -r -c "EXPLAIN (ANALYZE, VERBOSE) <问题查询文本>"
```

```sql
gsql -d postgres -p 25308 -r -c "SELECT schemaname, tablename, last_analyze, n_mod_since_analyze FROM pg_stat_all_tables WHERE schemaname='public' AND tablename='core_biz_table';"
```

```sql
gsql -d postgres -p 25308 -r -c "SELECT count(*) FROM pg_stat_activity WHERE state='active' AND now() - query_start > interval '5 min';"
```

```sql
gsql -d postgres -p 25308 -r -c "SELECT pid, now() - query_start as duration, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 5;"
```

**确认根因**: B4-RC-02
**证据**: 1. 存在超过20个运行时间大于30分钟的活跃查询（`OB-005`）。2. 这些查询的执行计划显示因统计信息滞后（`last_analyze` 为3天前，`n_mod_since_analyze` 超过百万）导致全表扫描（`OB-001`）。3. 线程池监控显示所有16个工作线程均被这些慢查询占用（`OB-015`），队列积压超200（`OB-014`）。4. 慢查询的并发启动时间与CM开始报告DN心跳超时（`OB-039`）的时间点吻合。根本原因是大量因统计信息过时而产生的慢查询长期占用所有工作线程，导致集群管理心跳无法处理，进而触发集群不可用。

### 修复措施

采取紧急措施恢复集群，并根治问题。

**修复操作**:

- 1. 紧急操作：通过 `cm_ctl switchover` 将业务切换到备集群。
- 2. 在原问题集群的CN上，使用 `SELECT pg_terminate_backend(pid)` 终止部分运行时间最长的慢查询，释放线程池资源。集群状态逐渐恢复。
- 3. 对 `public.core_biz_table` 执行 `ANALYZE VERBOSE` 更新统计信息。
- 4. 审查并优化问题查询，考虑增加缺失索引。
- 5. 调整 `autovacuum` 相关参数（`autovacuum_analyze_threshold`, `autovacuum_analyze_scale_factor`），确保频繁更新的表能及时分析。
- 6. 在监控中增加对长时间运行查询和线程池队列长度的告警。
