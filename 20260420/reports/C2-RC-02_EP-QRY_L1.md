# 高并发查询场景下work_mem配置过高导致节点内存耗尽与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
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
  - `work_mem` = `1GB`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-02** → **OB-020**: work_mem参数配置过高（如1GB），当大量并发查询同时执行排序、哈希连接等需要申请work_mem的操作时，每个会话可能申请接近work_mem上限的内存，导致节点物理内存被迅速耗尽，操作系统被迫将内存页交换（swap）到磁盘以释放空间。
- **OB-020** → **OB-004**: 操作系统swap使用率持续上升，导致数据库进程访问被交换到磁盘的内存页时，会产生大量的磁盘I/O等待。原本在内存中只需微秒级的操作，因涉及磁盘换页而延长至毫秒甚至秒级，直接表现为所有查询的响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心业务查询的响应时间（P99）从平时的100ms内飙升至5秒以上，大量用户投诉页面加载超时。通过gsql连接数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查数据库内部状态，排除常见的锁、慢SQL、IO等问题。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM dbe_perf.stat_all_tables ORDER BY seq_tup_read DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, backend_start, xact_start, query_start, query FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

**关键发现**: 发现大量活跃会话（约200个）正在执行包含排序（ORDER BY）和哈希连接（HASH JOIN）的复杂查询。work_mem参数显示为1GB。未发现明显的全表扫描或锁等待。活跃会话数在正常范围内。

**考虑的假设**: B1-RC-01, B2-RC-01, C4-RC-01
**排除的假设**: B1-RC-01（缺少必要索引）：检查执行计划未发现异常的全表扫描。, B2-RC-01（等待行锁被其他事务阻塞）：pg_stat_activity中wait_event_type未显示'Lock'。, C4-RC-01（磁盘I/O时延高）：初步iostat检查显示磁盘util和await在查询爆发前处于低位。

### 根因确认 [T+25m]

怀疑是系统资源瓶颈。登录数据库服务器，检查操作系统资源使用情况。

**确认根因**: C2-RC-02
**证据**: 1. 执行 `free -h` 和 `vmstat 2 5` 发现物理内存几乎耗尽，swap分区使用率在几分钟内从1%快速上升到40%并持续增长（OB-020）。
2. 执行 `ps aux | grep gaussdb | head -20` 查看数据库进程内存，VIRT（虚拟内存）值异常高。
3. 结合之前查到的`work_mem=1GB`和约200个活跃复杂查询，估算潜在内存需求：200个会话 * 1GB (work_mem上限) = 200GB，远超服务器物理内存（64GB）。
4. 通过 `gsql -c 'SELECT pid, query, (pg_stat_get_activity(pid)).memctx from dbe_perf.session_stat where state='active';'` （模拟查询，实际视图可能不同）观察会话内存上下文，确认多个会话正在使用大量内存进行排序和哈希操作。
根因是work_mem配置过高，在高并发执行内存密集型操作时，导致物理内存迅速耗尽，引发大量换页（swap），进而使所有查询的I/O等待时间激增，响应时间升高。

### 修复措施

动态调整work_mem参数，并优化应用查询。

**修复操作**:

- 使用gsql连接数据库，动态将work_mem调整为更合理的值：`gsql -c 'ALTER SYSTEM SET work_mem TO \'64MB\';'` 和 `gsql -c 'SELECT pg_reload_conf();'`。
- 建议应用侧对部分超大结果集的查询进行分页或优化，减少单次操作的数据量。
- 建立监控，对数据库节点的内存使用率、swap使用率设置告警阈值。
- 将优化后的work_mem参数写入postgresql.conf配置文件，确保重启后生效。
