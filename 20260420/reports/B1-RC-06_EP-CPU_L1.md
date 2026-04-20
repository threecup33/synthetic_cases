# 高并发写入场景下autovacuum清理滞后引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-06_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-06 — autovacuum清理速率追不上写入产生死元组速率 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_vacuum_cost_limit` = `200`
  - `autovacuum_vacuum_cost_delay` = `20ms`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务持续高并发写入，产生大量死元组。由于autovacuum的清理速度（受autovacuum_vacuum_cost_limit和autovacuum_vacuum_cost_delay限制）低于写入速度，导致表上的死元组比例持续累积，超过设定的autovacuum_vacuum_scale_factor阈值。
- **OB-007** → **OB-016**: 表上堆积的死元组导致后续的查询（即使是点查）需要扫描更多的物理行，增加了CPU计算开销。同时，autovacuum进程被触发后，会持续尝试清理这些死元组，其清理过程（标记、扫描、更新可见性映射、回收空间）本身也是CPU密集型操作。这两者叠加导致数据库进程CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过30分钟。告警来源为操作系统监控。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录数据库主节点，使用gsql连接数据库，首先确认当前活跃会话和资源消耗情况。

**观察到的现象**: OB-007, OB-016

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY backend_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::numeric/(n_live_tup+n_dead_tup), 4) as dead_ratio, last_autovacuum FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY n_dead_tup DESC LIMIT 10;"
```

```sql
top -c -u gaussdb -n 1 | head -20
```

**关键发现**: 1. pg_stat_activity显示有大量活跃的INSERT和SELECT会话。2. pg_stat_user_tables显示核心业务表`t_order`的死元组比例（dead_ratio）高达0.65，远超autovacuum_vacuum_scale_factor=0.2的阈值，且last_autovacuum时间在1小时前。3. top命令显示多个`gaussdb: autovacuum worker`进程和`gaussdb: walsender`进程CPU占用较高。

**考虑的假设**: C1-RC-01, C1-RC-02, B1-RC-06
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查pg_stat_statements和当前活跃查询，未发现异常的全表扫描语句。, C1-RC-02（高并发短查询CPU争抢）：虽然存在高并发查询，但CPU占用最高的进程是autovacuum worker，而非业务查询进程。

### 根因确认 [T+25m]

进一步分析autovacuum的清理进度和写入压力。

**确认根因**: B1-RC-06
**证据**: 1. 查询`t_order`表的历史写入速率：通过业务日志估算，该表近1小时的INSERT速率约为5000行/秒。2. 查询autovacuum进程状态：`SELECT pid, datname, relid, phase, heap_blks_total, heap_blks_scanned FROM pg_stat_progress_vacuum;` 显示autovacuum worker正在清理`t_order`表，但heap_blks_scanned进度缓慢。3. 计算清理速率：根据autovacuum_vacuum_cost_limit=200和autovacuum_vacuum_cost_delay=20ms，理论最大I/O成本为10000（200/0.02），但实际受限于表上的更新密度和I/O性能，清理速度远低于死元组的产生速度。证据表明，autovacuum的配置清理速率无法匹配业务高并发写入产生死元组的速率，导致死元组堆积，进而引发autovacuum进程和业务查询的CPU消耗激增。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 临时措施：在业务低峰期，对死元组比例极高的`t_order`表执行手动VACUUM ANALYZE，快速回收空间并更新统计信息：`gsql -d mydb -c 'VACUUM (VERBOSE, ANALYZE) t_order;'`。
- 参数调整：根据服务器I/O能力，适当调高`autovacuum_vacuum_cost_limit`（例如从200调整到1000），并考虑降低`autovacuum_vacuum_cost_delay`（例如从20ms调整到10ms），以提升单次autovacuum的清理吞吐量。
- 表级优化：对`t_order`表设置更激进的autovacuum阈值：`ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_analyze_scale_factor = 0.02);`，使其更早触发清理。
- 架构审视：建议业务侧考虑对`t_order`表进行分区，将autovacuum压力分散。
