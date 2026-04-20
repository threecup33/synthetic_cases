# 突发随机读负载导致磁盘I/O等待高企，进而引发CPU饱和告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=5) |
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
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-01** → **OB-028**: 业务应用发起大量随机点查询，导致存储设备需要频繁进行磁头寻道和随机数据块读取，磁盘I/O队列深度增加，平均服务时间（await）显著升高。
- **OB-028** → **OB-017**: 高磁盘I/O等待导致大量进程（包括数据库后端进程和操作系统进程）被阻塞在I/O系统调用上，这些进程处于不可中断睡眠状态（D状态），导致系统负载平均值（load average）急剧上升，远超CPU核心数。
- **OB-017** → **OB-016**: 高系统负载下，可运行队列中的进程数量激增，CPU调度器需要频繁进行上下文切换以处理这些进程。同时，数据库进程在获得CPU时间片后，需要处理大量已从磁盘读取到内存的数据（如解析、计算、返回结果），导致CPU在用户态和内核态都处于高利用率状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先检查系统负载和进程状态，怀疑是计算密集型查询或锁等待导致CPU高。

**观察到的现象**: OB-017, OB-028

**执行的命令**:

```sql
top -H -p `head -1 /opt/gaussdb/data/postmaster.pid`
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. top命令显示系统load average高达48（服务器为16核）。2. gsql查询显示大量活跃会话，查询多为简单的SELECT ... FROM table WHERE id=?，状态为active，无明显锁等待。3. iostat显示磁盘设备await指标持续在150ms以上，util接近100%。

**考虑的假设**: C1-RC-02, B3-RC-01
**排除的假设**: C1-RC-02: 高并发短查询CPU争抢。排除原因：查询本身简单，逻辑读成本应很低，但实际观察到高I/O等待。, B3-RC-01: 长事务未及时提交持锁。排除原因：session_stat视图未显示明显的锁等待事件（wait_event_type非Lock）。

### 根因确认 [T+20m]

结合业务反馈，确认在告警时间点附近，一个新的批量数据校验应用上线，该应用并发地对数千万条记录进行随机ID查询，以验证数据一致性。

**确认根因**: C4-RC-01
**证据**: 1. 通过 `gsql -c "SELECT schemaname, relname, seq_scan, idx_scan FROM pg_stat_user_tables WHERE schemaname='public' ORDER BY idx_scan DESC LIMIT 5;"` 发现目标表的索引扫描次数在告警时段内呈垂直上升曲线。2. 使用 `pidstat -d 1` 观察到大量gaussdb进程的kB_rd/s指标异常高，且为随机读模式。3. 与应用团队确认，该批量校验任务并发线程数设置为200，远超平时业务负载。

### 修复措施

与应用方协调，立即暂停批量校验任务。评估后，建议其调整方案：1. 降低并发度。2. 将随机查询改为按主键顺序批量查询，利用顺序读。3. 在业务低峰期执行。暂停任务后，系统指标在5分钟内恢复正常。

**修复操作**:

- 通知应用负责人紧急停止批量校验程序。
- 临时在数据库层面通过 `gsql -c "SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE application_name='data-validator';"` 终止相关会话。
- 与架构师评审应用查询模式，制定优化方案。
