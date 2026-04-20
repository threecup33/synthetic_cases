# 高并发报表查询触发OOM与Swap风暴，导致数据库磁盘I/O延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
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
  - `work_mem` = `128MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-02** → **OB-019**: work_mem参数配置过高，导致大量并发排序/哈希操作时，每个会话申请的内存总量（work_mem * 并发数）远超物理内存容量，触发操作系统OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-020**: OOM Killer频繁触发，导致数据库进程（如gaussdb、gsql）被随机杀死，数据库服务不稳定。系统为维持运行，将部分内存页交换（swap）到磁盘，以缓解内存压力，导致swap使用率持续上升。
- **OB-020** → **OB-028**: swap使用率持续升高，导致大量内存页需要在物理内存和swap磁盘分区之间频繁换入换出（page in/page out），产生大量额外的磁盘I/O。这些I/O与数据库本身的读写I/O叠加，导致磁盘I/O队列饱和，await（平均I/O等待时间）指标持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点所在服务器的磁盘I/O等待时间（await）持续超过200ms（正常<20ms），告警持续未恢复。同时，业务侧反馈多个报表查询响应时间变慢，部分查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录数据库主节点，首先检查操作系统和数据库负载。使用iostat确认磁盘await指标异常高，同时发现swap分区使用率在短时间内从5%飙升到60%并持续增长。检查系统日志（/var/log/messages）发现存在大量'Out of memory: Killed process'记录，被杀的进程包括gaussdb和gsql客户端。

**观察到的现象**: OB-028, OB-020, OB-019

**执行的命令**:

```sql
iostat -x 1
```

```sql
free -h
```

```sql
grep -i 'killed process' /var/log/messages
```

**关键发现**: 1. 磁盘await持续>200ms。2. Swap使用率60%且持续增长。3. 系统日志确认OOM Killer被触发，杀死了数据库相关进程。

**考虑的假设**: C4-RC-01, C4-RC-02, C2-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增)：检查pg_stat_statements未发现异常大量随机读的SQL。, C4-RC-02 (checkpoint致I/O突发)：检查pg_stat_bgwriter，checkpoint写入频率和数量在正常范围。

### 根因确认 [T+20m]

聚焦内存问题。通过gsql连接数据库，查询当前活跃会话的内存使用和参数配置。发现大量会话正在执行包含ORDER BY和GROUP BY的复杂报表查询，且这些会话的排序操作均在内存中进行（未产生temp files）。结合系统参数，发现work_mem被设置为128MB。估算在业务高峰时，并发执行此类查询的会话数约50个，理论上峰值内存消耗可达 128MB * 50 = 6.4GB，远超服务器剩余的可用物理内存（约2GB）。这直接导致了内存耗尽、OOM Killer触发、swap激增，进而引发磁盘I/O拥塞。

**确认根因**: C2-RC-02
**证据**: 1. `gsql -d postgres -c "SELECT pid, query, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%';"` 显示大量并发排序查询。2. `gsql -d postgres -c "SHOW work_mem;"` 返回 '128MB'。3. 结合`free -h`看到的剩余内存与并发会话数估算，内存需求远超供给。

### 修复措施

临时降低work_mem参数，并优化引发问题的SQL。长期方案需要评估业务并发模式和服务器资源。

**修复操作**:

- 1. 在业务低峰期，通过gsql执行 `ALTER SYSTEM SET work_mem TO '16MB';` 并 `SELECT pg_reload_conf();` 使配置生效。
- 2. 联系开发团队，对相关报表SQL进行优化，考虑增加索引减少排序数据量或分页查询。
- 3. 制定计划，对服务器进行内存扩容或对数据库进行读写分离，分散负载。
