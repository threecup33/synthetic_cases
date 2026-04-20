# shared_buffers配置过小引发连锁性能问题导致CPU告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-03** → **OB-028**: shared_buffers配置过小，导致数据库无法缓存足够的热数据页。大量查询需要从磁盘读取数据，引发频繁的物理I/O，使得磁盘I/O等待队列变长，await指标持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）高，意味着每个查询执行时，花费在等待磁盘响应上的时间显著增加，导致查询的整体响应时间（RT）异常升高。
- **OB-004** → **OB-005**: 查询响应时间升高到一定程度，从用户或监控视角看，大量查询长时间处于‘running’状态，看起来像是没有进展，因为大部分时间在等待I/O。
- **OB-005** → **OB-018**: 大量查询长时间处于‘running’状态，导致pg_stat_activity视图中‘state’为‘active’的会话数量持续累积，显示为大量活跃查询。
- **OB-018** → **OB-016**: 大量活跃查询并发执行，虽然大部分时间在等待I/O，但一旦数据从磁盘加载到内存，CPU需要密集处理这些数据（如过滤、计算、连接），导致CPU使用率被推高并持续超过90%。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-004
- 排除证据: DBA通过分析业务监控和数据库会话，发现业务QPS（每秒查询量）在告警前后保持稳定，并未出现突增。同时，查询dbe_perf.statement_history，未发现新上线或突变的、会导致随机读的SQL模式。使用iostat观察磁盘读写模式，发现读请求量（r/s）虽高但平稳，并非突发性增长，因此排除了随机读负载突增的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先使用top命令确认CPU使用率确实很高，且主要是gaussdb进程占用。随后连接数据库，查看当前活跃会话。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT datid, pid, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active' AND pid != pg_backend_pid();"
```

**关键发现**: top显示gaussdb进程CPU占用率达98%。gsql查询结果显示pg_stat_activity中有超过50个活跃（active）会话，其等待事件（wait_event）多为‘DataFileRead’（数据文件读取）。

**考虑的假设**: C4-RC-01, C4-RC-03
**排除的假设**: C4-RC-01 (通过检查业务QPS和iostat读写模式，确认负载未突增)

### 根因确认 [T+25m]

排除负载突增后，DBA开始分析数据库内部缓存效率。检查shared_buffers配置和缓存命中率。

**确认根因**: C4-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name='shared_buffers';"` 发现shared_buffers仅配置为128MB。进一步查询缓存命中率：`gsql -d postgres -c "SELECT sum(blks_hit)*100/(sum(blks_hit)+sum(blks_read)) AS cache_hit_ratio FROM dbe_perf.statio_all_tables;"`，结果显示缓存命中率仅为65%，远低于健康阈值（通常>99%）。结合大量‘DataFileRead’等待事件，确认根因为shared_buffers配置过小，导致缓存命中率极低，几乎所有查询都需要进行物理I/O。

### 修复措施

调整shared_buffers参数，并观察效果。

**修复操作**:

- 1. 评估主机可用内存（约32GB）。
- 2. 在业务低峰期，通过gs_guc工具动态调整shared_buffers参数：`gs_guc reload -D /gaussdb/data/db1 -c "shared_buffers=8GB"`。
- 3. 重启数据库实例使新配置生效（因shared_buffers非所有参数都支持动态加载）。
- 4. 重启后监控CPU使用率、磁盘I/O await及缓存命中率，确认CPU使用率下降至30%左右，缓存命中率提升至99.5%，问题解决。
