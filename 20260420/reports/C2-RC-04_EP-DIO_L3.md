# 后台进程内存泄漏引发swap风暴导致磁盘I/O等待激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-04** → **OB-019**: 数据库后台进程（如WAL writer、checkpointer）因内存泄漏导致其RSS（Resident Set Size）持续增长，最终耗尽系统物理内存，触发Linux OOM Killer强制终止进程以释放内存。
- **OB-019** → **OB-020**: OOM Killer虽然终止了部分进程，但内存泄漏进程可能被反复拉起或新的泄漏进程出现，系统内存压力持续存在，导致操作系统频繁使用swap空间作为内存扩展，swap使用率持续上升。
- **OB-020** → **OB-004**: 高swap使用率导致内存页频繁在物理内存和磁盘swap分区之间换入换出，产生大量额外的磁盘I/O。当数据库进程需要访问的数据页被换出时，必须等待缓慢的磁盘I/O将其换入，导致查询响应时间显著升高。
- **OB-004** → **OB-005**: 查询响应时间异常升高，部分复杂查询或需要大量内存的查询（如排序、Hash Join）因等待换页I/O而长时间处于‘active’状态，在pg_stat_activity中显示为长时间running且无进展。
- **OB-005** → **OB-028**: 大量查询因等待换页I/O而阻塞，这些I/O请求在磁盘队列中堆积。同时，系统正常的数据库读写I/O（如WAL写入、数据页刷盘）与换页I/O产生严重争抢，导致磁盘I/O等待时间（await）持续处于高位。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过gsql连接数据库，查询`SHOW shared_buffers;`，显示值为`16GB`。服务器总物理内存为`128GB`，shared_buffers占比仅为12.5%，符合GaussDB最佳实践（通常建议为总内存的25%-40%）。同时，使用`free -h`命令观察，发现`buff/cache`列数值正常且稳定，并未观察到被过度挤占而急剧下降的情况，因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘`/dev/sdb`（数据盘）的`await`指标持续超过200ms（正常<20ms），同时`iowait%`超过30%。业务侧反馈部分关键查询响应变慢。

**观察到的现象**: OB-028

### 排查过程 [T+15m]

DBA首先登录服务器，使用`iostat -x 1`确认磁盘await和iowait持续高位。检查数据库活跃会话，发现大量查询状态为‘active’但执行时间远超平时。初步怀疑是内存不足导致换页。

**观察到的现象**: OB-005, OB-020

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, now()-query_start AS duration FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 磁盘await持续在150-300ms间波动。pg_stat_activity显示有多个复杂分析查询已运行超过5分钟（平时约30秒）。使用`free -h`和`vmstat 1`发现swap使用率已达15%且`si`/`so`（换入/换出）持续有数值。

**考虑的假设**: C2-RC-01, C2-RC-04
**排除的假设**: C2-RC-01 (通过检查shared_buffers配置和系统cache状态排除)

### 根因确认 [T+45m]

排除shared_buffers问题后，聚焦于进程内存泄漏。检查系统日志发现OOM Killer记录。通过监控数据库进程内存变化，定位到具体泄漏进程。

**确认根因**: C2-RC-04
**证据**: 1. 检查`/var/log/messages`，发现多条`"oom-killer"`日志，被终止的进程名为`gaussdb`。2. 使用`ps aux --sort=-rss | head -20`持续观察，发现一个特定的`gaussdb`后台进程（非客户端连接进程）的RSS内存每10分钟增长约100MB，且从不下降，远超出其正常工作集大小。3. 结合`dbe_perf.session_memory`视图（GaussDB/openGauss特有）追踪该进程的内存上下文，发现`WALMemContext`上下文的内存使用量异常线性增长，与WAL写入量不匹配，指向WAL相关后台组件存在内存泄漏。

### 修复措施

由于是软件bug导致的内存泄漏，临时重启泄漏进程，长期需升级补丁。

**修复操作**:

- 1. 在业务低峰期，使用`kill -TERM <pid>`安全终止已确认的内存泄漏后台进程（如特定的WAL writer进程）。
- 2. 观察进程被监控系统自动拉起后，其RSS增长恢复正常，swap使用率逐渐下降，磁盘await指标回落至正常水平。
- 3. 向华为/openGauss社区提交问题报告，并规划在下一个维护窗口应用官方发布的相关内存泄漏修复补丁。
