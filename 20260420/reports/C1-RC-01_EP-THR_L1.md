# 大量并发全表扫描导致CPU过载与线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-01_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-01 — 大量并发全表扫描 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `thread_pool_attr` = `256, 4`
  - `max_connections` = `1000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-01** → **OB-016**: 多个应用连接同时执行未经优化的查询，导致数据库进程（backend）需要顺序读取大量数据页并进行处理，这些计算密集型操作持续消耗CPU资源，使系统CPU使用率飙升至接近100%。
- **OB-016** → **OB-014**: 由于CPU资源被全表扫描查询完全占用，导致每个查询的执行时间显著延长。线程池中的工作线程被这些慢查询长时间占用，无法及时释放以处理新到达的请求，新请求在队列中不断积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用连接数据库时出现大量超时，部分连接被拒绝。DBA登录数据库管理平台，发现CN节点的线程池队列积压告警持续触发。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先通过gsql连接到问题CN节点，检查当前活跃会话和系统资源状态。

**观察到的现象**: OB-014, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%Worker%' AND status='queue';"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/*/comm | grep -v grep | awk '{print $2}'`
```

**关键发现**: 1. 活跃会话数（active）接近max_connections上限。2. 线程池状态显示有超过150个请求在队列中等待。3. top命令显示gaussdb进程的多个子线程CPU使用率合计超过95%，系统load average达到48（系统为16核）。

**考虑的假设**: B4-RC-01, C1-RC-02
**排除的假设**: B4-RC-01（线程池大小配置不足）：检查thread_pool_attr配置为‘256,4’，总工作线程数1024，远大于当前活跃连接数，配置本身充足。, C1-RC-02（高并发短查询CPU争抢）：通过检查pg_stat_activity，发现大量长时间运行的查询，并非短查询特征。

### 根因确认 [T+15m]

DBA进一步分析长时间运行查询的具体执行计划，以定位CPU消耗的源头。

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query, query_start, state FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d mydb -p 25308 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_sales_table WHERE sale_date > '2023-01-01';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM pg_stat_user_tables ORDER BY seq_tup_read DESC LIMIT 5;"
```

**确认根因**: C1-RC-01
**证据**: 1. 多个活跃会话执行的查询模式相似，均涉及对数亿行的大表进行范围扫描。2. EXPLAIN结果显示关键查询均使用了Seq Scan（全表扫描），且执行时间长达数十秒。3. pg_stat_user_tables显示目标大表（large_sales_table）的seq_tup_read（顺序扫描读取的行数）在短时间内激增了数十亿。结合高CPU使用率，确认根因为大量并发会话同时执行全表扫描操作。

### 修复措施

采取紧急限流与长期优化相结合的措施。

**修复操作**:

- 紧急：通过连接池或应用侧限制对问题大表的并发查询数量，缓解CPU压力。
- 优化：在 `large_sales_table` 表的 `sale_date` 字段上创建索引：`CREATE INDEX idx_sales_date ON large_sales_table(sale_date);`。
- 复盘：推动业务开发规范，要求重要查询必须经过执行计划审核，避免生产环境出现无索引的全表扫描。
