# 高并发短查询导致CPU饱和与查询RT飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,8'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-02** → **OB-015**: 大量并发短查询同时到达，每个查询都需要一个数据库工作线程来处理，导致配置的 max_connections 或线程池大小被迅速占满。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新到达的查询请求无法立即获得处理线程，只能在队列中等待，形成积压。
- **OB-014** → **OB-016**: 大量活跃线程并发执行短查询，每个查询都需要进行解析、优化、执行等CPU密集型操作，导致系统CPU使用率持续处于高位。
- **OB-016** → **OB-017**: CPU使用率饱和导致大量进程（包括数据库工作线程和排队等待的线程）在CPU运行队列中等待调度，系统负载平均值（load average）因此持续超过物理CPU核心数。
- **OB-017** → **OB-004**: 高系统负载导致CPU调度延迟增加，每个查询从获得CPU时间片到执行完成的整体时间变长，表现为查询响应时间（RT）异常升高。

## 误导假设

### 假设 1: C1-RC-01 — 大量并发全表扫描

- 支持该假设的 OB: OB-016, OB-017
- 排除证据: 通过查询 dbe_perf.statement 视图，发现当前活跃的SQL语句均为简单的点查或小范围扫描（如 `SELECT * FROM users WHERE id = ?`），执行计划显示为索引扫描（Index Scan），并未出现全表扫描（Seq Scan）。同时，检查 pg_stat_user_tables 发现 seq_scan 和 seq_tup_read 计数在告警期间无明显突增。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易接口平均响应时间（RT）从平时的50ms飙升至超过2秒，大量请求超时，用户投诉无法完成交易。通过监控大盘初步观察，数据库主节点查询RT P99值异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和系统资源使用情况。

**观察到的现象**: OB-015, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/../stat | awk '{print $4}'`
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_statistics ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT query, query_plan FROM dbe_perf.statement WHERE state='active' LIMIT 5;"
```

**关键发现**: 1. pg_stat_activity 显示有近1000个活跃（active）会话。2. top命令显示gaussdb进程的多个子线程CPU使用率很高，系统整体CPU使用率稳定在95%以上，load average达到32（机器为16核）。3. session_cpu_statistics 显示大量会话的CPU时间在快速增长。4. 查看活跃语句，发现都是简单的基于主键的SELECT查询。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01：怀疑是大量全表扫描导致CPU高，但检查活跃语句的执行计划均为索引扫描，且 pg_stat_user_tables 的 seq_scan 计数未突增，故排除。

### 根因确认 [T+15m]

进一步分析应用连接模式和查询特征，确认根因。

**确认根因**: C1-RC-02
**证据**: 1. 与应用团队确认，此时正值业务高峰，并发用户数激增。2. 检查连接池配置，发现应用端连接池最大连接数设置为800，且未设置合理的等待超时。3. 通过 gsql 连续执行 `SELECT count(*) FROM pg_stat_activity WHERE state='active';`，观察到活跃连接数持续在 max_connections (1000) 附近波动。4. 分析 dbe_perf.thread_wait_status，发现大量线程状态为‘running’，且等待事件为‘CPU’，表明CPU是主要瓶颈。5. 综合现象：高并发（接近max_connections）、短查询（简单索引查询）、CPU饱和、负载高、RT飙升，符合‘高并发短查询CPU争抢’的特征。

### 修复措施

采取临时限流和长期优化相结合的措施。

**修复操作**:

- 【临时】与业务方协调，通过应用层或接入层对非核心交易进行限流降级，降低数据库并发压力。
- 【临时】在数据库端，谨慎调整 thread_pool_attr 参数，尝试增加工作组数量以改善CPU调度效率（例如从‘16,8’调整为‘32,8’），并观察效果。
- 【长期】推动应用优化：a) 优化连接池配置，设置合理的最大连接数和获取连接超时时间。b) 引入查询缓存（如Redis），减少对数据库的重复简单查询。c) 考虑对数据库进行读写分离，将部分读流量导向备库。
- 【长期】监控加固：对活跃连接数、CPU使用率、查询RT设置更精细的告警阈值。
