# 高并发短查询导致CPU争抢引发线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_size` = `64`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-02** → **OB-016**: 大量并发执行的短查询（如点查、简单聚合）在极短时间内争抢CPU时间片，导致系统整体CPU使用率持续处于高位。
- **OB-016** → **OB-004**: CPU资源饱和导致查询任务在运行队列中等待调度的时间显著增加，每个查询的实际执行时间（CPU时间+等待时间）变长，表现为查询响应时间（RT）异常升高。
- **OB-004** → **OB-014**: 查询响应时间变长导致每个连接/线程占用时间增加。当新的连接请求到达时，由于活跃线程数已达到配置上限（thread_pool_size），新请求无法立即分配到工作线程，只能在队列中等待，形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点连接池队列积压，大量应用连接请求超时或被拒绝。通过gsql连接数据库执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查线程池状态和活跃会话。

**观察到的现象**: OB-014, OB-016, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE status='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%' AND wait_status='queue';"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/stat | awk '{print $4}'`
```

**关键发现**: 1. 活跃会话数约60个，未达到max_connections上限。2. 线程池工作线程（worker）状态显示大部分为‘running’，但有约20个请求处于‘queue’状态。3. top命令显示gaussdb进程下大量线程CPU使用率很高，系统整体CPU使用率（us+sy）达到95%。

**考虑的假设**: C1-RC-01, C1-RC-02, B4-RC-01
**排除的假设**: C1-RC-01：检查pg_stat_statements未发现大量全表扫描语句。, B4-RC-01：thread_pool_size=64对于当前业务规模是合理的，问题在于线程被长时间占用，而非配置不足。

### 根因确认 [T+15m]

深入分析当前正在执行的SQL和系统负载。

**确认根因**: C1-RC-02
**证据**: 1. 执行 `gsql -d postgres -c "SELECT query, state, to_char(now() - query_start, 'HH24:MI:SS') as duration FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 20;"` 发现大量执行时间在1-5秒的简单SELECT和UPDATE语句（本应在毫秒级完成）。2. 执行 `gsql -d postgres -c "SELECT datname, usename, application_name, count(*) FROM dbe_perf.session_stat WHERE state='active' GROUP BY 1,2,3 ORDER BY 4 DESC;"` 发现来自同一应用（如‘myapp’）的并发连接数超过50个，且都在执行类似的短查询。3. 结合操作系统监控（如vmstat 1），观察到CPU的r（运行队列）长度持续超过CPU核数，且us（用户态）CPU占比极高，符合高并发计算密集型任务特征。确认根因为来自同一应用的高并发短查询导致CPU资源争抢。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时】联系应用方，临时降低该批查询的并发度。
- 【优化】建议应用方引入连接池，控制到数据库的并发连接数，并优化批量查询逻辑，减少不必要的频繁点查。
- 【监控】在dbe_perf.statement_history中设置告警规则，对特定高并发简单查询模式进行监控。
