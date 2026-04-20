# 长连接内存泄漏触发OOM Killer导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `memory_detail_tracking` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-03** → **OB-019**: 应用使用连接池，但未正确配置连接回收或存在内存泄漏的会话，导致数据库后端进程（backend process）的内存使用量随运行时间线性增长，最终耗尽节点物理内存，触发操作系统OOM Killer。
- **OB-019** → **OB-004**: OOM Killer强制终止了关键的后端进程（如执行查询的进程或WAL writer），导致正在执行的查询被中断，新的查询需要等待新的进程启动或资源恢复，同时系统因内存回收和进程重启产生额外开销，整体查询响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，监控系统显示数据库主节点（Primary）的查询平均响应时间（P95）从正常的50ms内飙升至5秒以上，应用侧出现大量超时告警和用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主节点，首先检查当前活动会话和资源使用情况。

**观察到的现象**: OB-019, OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, pid, client_addr, state, query_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
dmesg | tail -20
```

**关键发现**: 1. `pg_stat_activity`显示有大量'idle'状态的连接，但活跃查询数量正常。2. `top`命令显示系统可用内存极低，swap使用率很高。3. `dmesg`日志中发现约在告警时间点有`[Out of memory: Kill process ... (gaussdb)]`的记录，确认OOM Killer被触发。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-03
**排除的假设**: C2-RC-01: shared_buffers配置为16GB，在总内存64GB的机器上占比合理，未过度挤占OS cache。, C2-RC-02: 检查`dbe_perf.session_memory_detail`视图，未发现单会话因`work_mem`设置导致异常高内存消耗的查询。

### 根因确认 [T+45m]

深入排查内存泄漏的源头。由于OOM Killer杀死了进程，需要分析进程被杀前的内存增长模式。检查数据库内存上下文统计和长连接信息。

**确认根因**: C2-RC-03
**证据**: 1. 查询`dbe_perf.session_memory_detail`和`dbe_perf.memory_node_detail`视图，发现多个`ClientConnection`类型的内存上下文在长时间（数天）内持续增长，且与特定的应用用户（usename）和客户端地址（client_addr）关联。这些连接状态为'idle'但内存未被释放。2. 与应用团队确认，其使用的连接池配置了较长的连接保活时间，但未设置正确的`idle_in_transaction_session_timeout`或定期重置连接。3. 对比这些长连接的内存上下文大小与新建连接的内存上下文，前者是后者的数十倍，表明存在会话级内存泄漏。

### 修复措施

临时重启泄漏内存的会话以快速恢复，长期修复应用连接池配置并定位泄漏代码。

**修复操作**:

- 1. 临时措施：使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE usename = '[泄漏应用用户]' AND state = 'idle' AND age(now(), query_start) > interval '1 hour';` 终止可疑的长空闲连接。
- 2. 在数据库层面，为应用用户设置`ALTER ROLE [app_user] SET idle_in_transaction_session_timeout = '10min';`，防止事务空闲连接长期占用内存。
- 3. 建议应用团队：a) 检查并修复连接池配置，确保空闲连接定期被回收重建。b) 检查应用代码，确保在数据库会话中使用的游标、临时对象等被正确关闭和释放。c) 考虑在应用侧增加连接健康检查，主动重置内存异常增长的连接。
