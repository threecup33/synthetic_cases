# shared_buffers配置过小导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-03** → **OB-028**: shared_buffers配置过小，导致数据库无法缓存足够的热数据页。当查询需要访问的数据不在内存缓存中时，必须从磁盘读取，引发大量物理I/O请求，使得磁盘I/O等待队列变长，await指标持续升高。
- **OB-028** → **OB-031**: 磁盘I/O等待队列持续积压，导致每个I/O请求的平均服务时间（包括排队时间和实际读写时间）显著增加，表现为存储读写延迟（如iostat的await或avgqu-sz）突然增高。
- **OB-031** → **OB-004**: 查询执行过程中，大量时间消耗在等待磁盘I/O响应上，导致单个查询的物理执行时间（不包括CPU计算和锁等待）大幅增加，最终体现为用户感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队反馈，核心业务报表查询响应时间从平时的秒级骤升至分钟级，部分查询超时，用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和系统负载。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, backend_start, xact_start, query_start, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 发现大量活跃查询状态为‘active’，等待事件多为‘DataFileRead’和‘DataFilePrefetch’。CPU使用率正常（约30%），但iostat显示磁盘await高达150ms以上。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-01
**排除的假设**: C4-RC-01：检查近期业务量，未发现明显突增，且慢查询涉及的表是固定的核心表，非新引入的随机读负载。, C4-RC-02：检查pg_stat_bgwriter和最近checkpoint时间，未发现异常频繁的checkpoint。, B1-RC-01：对慢查询语句执行EXPLAIN ANALYZE，发现执行计划正确使用了主键索引，但执行步骤中‘Buffers: shared hit’比例极低，‘shared read’比例极高。

### 根因确认 [T+30m]

基于‘shared read’比例高的线索，DBA深入检查数据库缓存命中率和shared_buffers配置。

**确认根因**: C4-RC-03
**证据**: 1. 查询缓存命中率：`gsql -d postgres -c "SELECT datname, blks_hit, blks_read, round(blks_hit*100.0/(blks_hit+blks_read+1),2) as hit_ratio FROM dbe_perf.statement;` 发现相关数据库的缓存命中率低于70%。
2. 检查shared_buffers配置：`gsql -d postgres -c "SHOW shared_buffers;"` 显示仅为128MB。
3. 评估数据规模：`gsql -d postgres -c "SELECT pg_database_size('业务库名');"` 显示数据库大小超过50GB。核心报表查询涉及的表总大小超过10GB。128MB的shared_buffers远不足以缓存热点数据，导致几乎所有查询都需要从磁盘读取数据，引发I/O瓶颈。

### 修复措施

动态调整shared_buffers参数并观察效果，后续制定计划在维护窗口进行永久性调整。

**修复操作**:

- 1. 在业务低峰期，使用gsql连接数据库，动态调整shared_buffers（需重启生效的参数，此操作为验证性调整）：`gs_guc reload -D /gaussdb/data/db1 -c "shared_buffers=8GB"`。
2. 安排重启主库（在备库可读的情况下，短暂影响）：`gs_ctl restart -D /gaussdb/data/db1 -M primary`。
3. 重启后，监控磁盘I/O await指标和查询响应时间，确认await下降至正常水平（<20ms），报表查询响应时间恢复至秒级。
4. 将优化后的参数（shared_buffers=8GB，约为系统内存的25%）写入postgresql.conf配置文件。
