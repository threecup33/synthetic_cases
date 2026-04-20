# 长连接内存泄漏引发OOM与Swap风暴，最终导致磁盘I/O等待率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-03** → **OB-019**: 应用层连接池配置不当，导致大量长连接（如Java应用未正确关闭PreparedStatement或ResultSet）持续占用并累积内存，最终耗尽系统物理内存，触发Linux OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-020**: OOM Killer虽然终止了部分进程，但内存压力并未根本解除。系统开始频繁使用swap分区作为内存扩展，将不活跃的内存页换出到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 高swap使用率意味着大量内存页需要在物理内存和磁盘swap分区之间交换。当数据库进程（如backend、autovacuum）需要访问被换出的内存页时，会产生大量的磁盘I/O等待（await），导致磁盘I/O等待率持续高位运行。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待率（await）持续超过100ms，远超正常基线（<20ms）。同时，业务侧反馈部分查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA首先怀疑是存储硬件或高并发查询导致I/O瓶颈。登录主节点，使用iostat和top命令查看系统状态。发现磁盘util接近100%，await指标高。但CPU使用率并不高，且pg_stat_activity中活跃查询数量正常，未发现大量全表扫描或排序溢出。

**观察到的现象**: OB-017, OB-020

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
top -b -n 1 | head -20
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

**关键发现**: 磁盘I/O饱和，但数据库负载看似不高。注意到系统load average远高于CPU核数，且swap分区使用率在缓慢增长。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-05
**排除的假设**: C4-RC-01 (随机读负载突增)：未在pg_stat_statements中发现新的高IOPS查询模式。, C4-RC-02 (checkpoint I/O突发)：检查pg_stat_bgwriter，checkpoint频率和写入量正常。, C4-RC-05 (存储硬件性能退化)：查看存储阵列监控，未发现硬件告警，且历史性能曲线平稳。

### 根因确认 [T+30m]

高load和swap使用率提示内存可能存在问题。检查系统日志/var/log/messages，发现近期有OOM Killer记录，杀死了几个gsql backend进程。进一步检查数据库连接和内存使用。发现存在大量空闲但建立时间很长的连接，且这些连接占用的内存（通过pg_backend_memory_contexts视图估算）异常偏高，总和远超work_mem配置所能解释的范围。结合应用日志分析，确认某应用服务存在数据库连接内存泄漏（未正确释放游标和语句句柄）。

**确认根因**: C2-RC-03
**证据**: 1. 系统日志确认OOM Killer触发（OB-019）。2. 通过`gsql -d postgres -c "SELECT pid, client_addr, application_name, state, backend_start, (SELECT sum(totalsize) FROM pg_catalog.pg_backend_memory_contexts WHERE pid = s.pid) as mem_used FROM dbe_perf.session_stat s ORDER BY backend_start;"` 查询，发现大量长生命周期（backend_start为几天前）的空闲（state='idle'）连接，其mem_used值异常高（几十MB到上百MB），且持续累积。3. 与应用团队核对，确认其使用的连接池和代码逻辑存在缺陷，导致PreparedStatement未关闭。

### 修复措施

修复应用层内存泄漏问题，并临时重启数据库释放泄漏的内存。

**修复操作**:

- 1. 协调应用团队紧急修复代码，确保数据库资源（Connection, Statement, ResultSet）在使用后正确关闭。
- 2. 在业务低峰期，使用`gs_ctl restart -D /gaussdb/data`重启主库GaussDB进程，强制释放所有连接泄漏的内存。
- 3. 重启后，监控显示swap使用率下降，磁盘await恢复正常。
- 4. 长期措施：考虑在数据库层面配置`idle_in_transaction_session_timeout`和更积极的连接池探活策略，并加强应用侧数据库资源使用的代码审查。
