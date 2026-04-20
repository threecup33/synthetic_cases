# 促销活动期间并发报表查询触发OOM导致集群性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `8GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-05** → **OB-019**: 多个并发查询同时执行Hash Join，每个Hash Join根据work_mem配置在内存中构建哈希表，导致进程总内存需求急剧增加，超出物理内存上限，触发Linux OOM Killer强制终止进程以释放内存。
- **OB-019** → **OB-020**: OOM Killer触发后，数据库进程被强制终止，导致连接中断和事务回滚。系统为避免再次触发OOM，开始将部分内存页交换（swap）到磁盘，以缓解内存压力，导致swap使用率持续上升。
- **OB-020** → **OB-028**: swap活动增加导致磁盘I/O负载加重，正常的数据库读写I/O（如数据页访问、WAL写入）需要与swap I/O竞争磁盘带宽，导致磁盘I/O等待时间（await）显著升高，存储响应变慢。
- **OB-028** → **OB-005**: 高磁盘I/O等待导致依赖磁盘读取（如全表扫描、索引扫描）或写入（如checkpoint、脏页刷盘）的SQL语句执行缓慢，在pg_stat_activity中表现为长时间处于‘active’状态但无进展。
- **OB-005** → **OB-004**: 大量SQL语句因等待I/O而长时间运行无进展，阻塞了后续查询的执行，导致应用端感知的查询响应时间（P99/P95）异常升高，最终触发应用超时和用户投诉。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过gsql连接数据库查询关键内存配置：`SHOW shared_buffers;` 结果显示为8GB。检查系统总内存为64GB，shared_buffers占比仅为12.5%，远未达到挤占OS cache的常见阈值（如50%）。同时，查看`dbe_perf.session_memory`和`dbe_perf.session_memory_detail`视图，发现大量会话的‘workmem’和‘hashjoin’内存使用量极高，且与并发查询数正相关，而非shared_buffers相关的‘shared memory’占用异常。这排除了shared_buffers配置过高是主因。

## 诊断过程

### 告警触发 [T+0m]

上午10:00，业务大促活动开始后不久，监控平台连续收到大量应用超时告警。DBA登录监控系统，发现数据库集群的P99查询响应时间从平时的200ms飙升至15秒以上，用户投诉页面加载超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接到协调节点（CN），检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, state, query, now() - xact_start AS xact_duration, now() - query_start AS query_duration FROM pg_stat_activity WHERE state = 'active' ORDER BY query_duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE memory > 1000000 ORDER BY memory DESC LIMIT 20;"
```

**关键发现**: 发现大量会话处于‘active’状态，且执行时间（query_duration）已超过30秒。这些会话执行的SQL多为多表关联的复杂报表查询。同时，session_stat显示多个会话的内存使用量异常高，达到数百MB。

**考虑的假设**: C2-RC-01, C2-RC-05
**排除的假设**: C2-RC-01 - 检查shared_buffers配置和系统内存使用后排除，详见red_herrings部分。

### 根因确认 [T+25m]

进一步排查操作系统层面和数据库内存使用细节，定位根本原因。

**确认根因**: C2-RC-05
**证据**: 1. 检查操作系统日志（/var/log/messages）发现多条OOM Killer记录，被杀进程均为GaussDB的worker进程。2. 使用`top`和`free -h`命令确认，在告警时段内，系统可用内存耗尽，swap使用率从1%快速上升到40%。3. 通过`iostat -x 1`观察到磁盘await指标持续在100ms以上。4. 深入分析`dbe_perf.session_memory_detail`，结合`pg_stat_activity`中的查询文本，确认高内存会话均在执行包含Hash Join的SQL。每个Hash Join操作根据work_mem（64MB）配置尝试在内存中构建哈希表。在1000个最大连接数下，仅需十几个并发执行此类查询，其理论内存消耗（~64MB * N）就可能接近或超过物理内存。业务高峰时并发执行了超过20个此类报表查询，导致总内存需求爆炸性增长，触发OOM。

### 修复措施

采取临时限流和长期优化措施。

**修复操作**:

- 1. 紧急措施：通过连接池或数据库层面（如设置`statement_mem`或`resource pool`）限制并发执行复杂报表查询的数量，并kill部分已长时间运行的查询以快速释放内存。
- 2. 参数调优：评估后，将`work_mem`从64MB适当下调至16MB，并设置`hashjoin`相关的`enable_hashjoin`为off，引导优化器优先使用Merge Join或Nested Loop Join（针对当前业务SQL模式）。
- 3. 查询优化：与开发团队协作，为报表查询中用于关联的大表添加合适的索引，避免全表扫描和Hash Join。
- 4. 资源隔离：规划为报表类业务创建独立的资源池（Resource Pool），限制其总内存和并发数。
