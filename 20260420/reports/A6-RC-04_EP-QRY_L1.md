# 主DN进程因存储I/O无响应挂起导致集群查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_active_statements` = `200`
  - `statement_timeout` = `30min`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-04** → **OB-005**: 数据库主DN进程在执行一个涉及大表全表扫描的查询时，需要从存储设备读取大量数据页。由于底层存储设备（如SAN/NAS）出现间歇性I/O延迟抖动或路径故障，导致read()系统调用长时间阻塞等待I/O响应，而数据库内核未设置I/O超时机制，进程因此被挂起，查询状态持续显示为‘running’但无任何进展。
- **OB-005** → **OB-004**: 该被挂起的查询长时间占用数据库连接和计算资源，导致后续依赖相同表或资源的其他查询在获取锁或读取数据时被阻塞排队。从应用视角看，大量并发查询的响应时间（RT）从正常的毫秒级飙升至数十秒甚至超时，整体服务性能严重退化。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警及业务方投诉，称核心交易系统的多个查询接口响应时间（P99）从平时的50ms内异常升高至15秒以上，大量请求超时失败。应用日志显示连接池出现等待。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN，查询当前活动会话以定位慢查询。发现大量会话状态为‘active’，但执行时间远超常态。进一步检查锁等待和资源使用情况。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datid, pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT relation::regclass, locktype, mode, granted, pid, wait_event_type, wait_event FROM pg_locks l JOIN dbe_perf.session_statistics s ON l.pid = s.pid WHERE NOT granted ORDER BY query_start;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, node_host, node_port, state FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 发现一个位于`dn_6001_6002`（主DN）上的会话（pid=8848）已运行超过20分钟，执行一个`SELECT COUNT(*) FROM large_transaction_table WHERE ...`的查询，状态为‘active’。2. 其他多个会话在等待`AccessShareLock`，被阻塞对象正是`large_transaction_table`。3. 集群状态正常，所有DN在线。4. 该挂起会话的`wait_event_type`为‘IO’，`wait_event`为‘DataFileRead’。

**考虑的假设**: B2-RC-01, B4-RC-02, A6-RC-04
**排除的假设**: B2-RC-01: 锁等待排查未发现该会话持有阻塞其他会话的排他锁，且其自身也在等待I/O。, B4-RC-02: 线程池未满，活跃会话数远未达到max_active_statements配置上限。

### 根因确认 [T+25m]

怀疑是底层存储I/O问题导致进程挂起。登录到主机`dn_6001_6002`所在服务器，检查操作系统层面该数据库进程的状态和I/O活动。

**确认根因**: A6-RC-04
**证据**: 1. 使用`ps aux | grep 8848`确认进程存在且CPU使用率为0%。2. 使用`strace -p 8848`跟踪进程，发现其反复卡在`read()`系统调用上，尝试从某个数据文件描述符读取数据，但无返回。3. 检查存储阵列监控，发现承载该DN数据目录的LUN在故障时间段内出现了极高的延迟（>5s）和间歇性路径故障。4. 数据库错误日志（`pg_log/postgresql-*.log`）中未记录该会话的报错或超时信息，表明数据库内核未因I/O长时间无响应而主动中断该查询。结合`statement_timeout`设置为30分钟，该会话将持续挂起直至超时或存储恢复。

### 修复措施

由于该挂起进程阻塞了众多关键查询，决定立即终止该会话以恢复服务，并联合存储团队排查底层I/O故障。

**修复操作**:

- 在CN上执行：`SELECT pg_terminate_backend(8848);` 终止挂起的会话。
- 会话终止后，观察`dbe_perf.session_statistics`，确认对`large_transaction_table`的锁被释放，积压的查询快速完成，应用响应时间恢复正常。
- 联系存储团队，检查并修复存储网络路径和LUN的异常延迟问题。
- 评估并调整关键批处理查询的执行时间窗口，避免在业务高峰时段触发全表扫描等重I/O操作。
