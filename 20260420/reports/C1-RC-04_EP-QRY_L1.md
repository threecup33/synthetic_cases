# 高并发并行查询配置不当导致CPU资源耗尽与查询响应延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_active_global_statements` = `1024`
  - `query_dop` = `8`
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-04** → **OB-016**: 系统参数 `max_active_global_statements` 和 `query_dop` 配置过高，导致大量并发查询均以高并行度执行。每个并行查询会创建多个工作线程（workers）同时扫描数据，这些线程在CPU上激烈争抢，使得系统CPU使用率持续处于高位。
- **OB-016** → **OB-004**: CPU使用率持续超过90%，导致CPU资源成为瓶颈。所有正在执行的查询（包括并行查询本身）的线程都因无法及时获得CPU时间片而等待调度，查询处理速度显著下降，整体响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控系统触发大量超时告警，多个关键报表查询的响应时间从平时的2-3秒飙升至30秒以上，部分查询超时失败。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，检查当前活动会话和系统负载。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
top -c -u gaussdb
```

```sql
gsql -d postgres -c "SELECT node_name, cpu_usage, memory_usage FROM dbe_perf.global_threadpool_status;"
```

**关键发现**: `pg_stat_activity` 显示有大量活跃的复杂分析查询。`top` 命令显示 `gaussdb` 进程的CPU使用率持续在95%以上，系统负载（load average）远高于CPU核心数。`dbe_perf.global_threadpool_status` 显示所有CN节点的CPU使用率均超过90%。

**考虑的假设**: C1-RC-01, C1-RC-02, C1-RC-04
**排除的假设**: C1-RC-01：检查慢查询的执行计划，发现大部分查询确实使用了并行扫描，但驱动表本身数据量适中，且使用了索引，并非无索引的全表扫描。, C1-RC-02：检查查询类型，并非大量简单的点查，而是复杂的多表关联分析查询，不符合‘高并发短查询’的特征。

### 根因确认 [T+15m]

深入分析查询执行特性和系统配置，定位到并行度配置问题。

**确认根因**: C1-RC-04
**证据**: 1. 使用 `EXPLAIN (VERBOSE, COSTS OFF)` 分析一个典型慢查询，发现其执行计划显示 `dop: 8`，意味着该查询在单个DN上会启动8个工作线程并行执行。
2. 检查系统参数：`gsql -d postgres -c "SHOW query_dop;"` 返回 `8`。`gsql -d postgres -c "SHOW max_active_global_statements;"` 返回 `1024`。
3. 结合 `pg_stat_activity` 中观察到的数十个并发复杂查询，计算理论并行工作线程数：并发查询数 * query_dop * DN数。该数值远超CN节点的物理CPU核心数，导致严重的CPU资源超卖和调度竞争。
4. 临时将当前会话的 `query_dop` 设置为1后重跑相同查询，响应时间恢复至正常水平（3秒内），且CN节点的CPU使用率在该查询执行期间显著下降。这直接证明了高并行度配置是导致CPU争抢和响应时间升高的根本原因。

### 修复措施

调整并行查询相关参数，并优化应用查询模式。

**修复操作**:

- 在业务低峰期，通过 `gsql` 连接数据库，执行 `ALTER SYSTEM SET query_dop TO 2;` 将全局默认并行度从8下调至2，以适应现有的硬件资源。
- 评估并适当调低 `max_active_global_statements` 参数，限制系统整体并发度。
- 建议应用侧对部分非常复杂的查询，在SQL语句中使用 `/*+ dop(1) */` Hint进行个性化并行度控制，避免其过度消耗资源。
- 制定监控规则，对CN节点CPU使用率和活跃并行查询数量进行持续监控。
