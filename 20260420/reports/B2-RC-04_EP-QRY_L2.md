# 存储过程死循环导致数据库线程池耗尽与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `100`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 应用程序调用了一个包含逻辑错误的存储过程，该过程内部存在死循环（如WHILE循环退出条件永远不满足），导致该SQL会话持续占用CPU进行计算，永不返回结果，状态长期为‘active’且无进展。
- **OB-005** → **OB-015**: 由于多个会话并发调用了同一个有问题的存储过程，每个会话都进入死循环状态并持续占用一个数据库工作线程（backend process）。当此类会话数量累积到等于或超过max_connections配置时，数据库活跃线程数达到上限，无法再接受新的连接请求。
- **OB-015** → **OB-004**: 活跃线程数达到上限后，新的业务查询请求无法获取到数据库工作线程，在应用连接池层面表现为连接获取超时，或者请求在操作系统TCP层排队。对于已连接到数据库但未执行死循环存储过程的其他正常查询，也可能因为系统资源（CPU）被死循环进程完全占用而响应变慢，最终从应用视角看，整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，称核心交易系统的多个前端页面响应时间从平时的毫秒级飙升到数十秒，部分请求超时失败。监控大盘显示数据库平均响应时间（RT）曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活动会话和系统负载。发现大量会话长时间处于‘active’状态，执行同一个存储过程调用，且运行时间远超正常值。同时，活跃会话数已达到max_connections上限。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_conn_count FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SHOW max_connections;"
```

**关键发现**: 1. 有超过80个会话的state为‘active’，且query字段均为‘CALL problematic_proc(...);’。2. 这些会话的duration（运行时间）均已超过8分钟，而该存储过程正常应在秒级完成。3. 活跃会话数（98）已接近max_connections（100）。

**考虑的假设**: B2-RC-01, B2-RC-02, B2-RC-04
**排除的假设**: B2-RC-01：检查pg_locks视图，未发现这些长时间运行的会话持有或等待行锁，排除了锁等待阻塞。, B2-RC-02：检查操作系统iostat，磁盘I/O等待（await）和利用率均处于低位，排除了I/O瓶颈导致语句Hang。

### 根因确认 [T+15m]

DBA联系开发人员，获取了存储过程problematic_proc的源代码进行审查。同时，为了确认进程状态，DBA对其中一个长时间运行的会话PID进行了strace跟踪和pstack采样。

**确认根因**: B2-RC-04
**证据**: 1. 源代码审查发现，该存储过程中有一个WHILE循环，其退出条件依赖于一个外部传入的参数和一个全局临时表中的数据。由于近期业务逻辑变更，该条件在某些场景下永远无法满足，导致循环无限进行。2. 对PID执行 `pstack <pid>` 显示堆栈反复停留在存储过程内循环体的代码地址上。`strace -p <pid>` 显示进程持续在执行nanosleep（对应数据库内部的pg_usleep）和计算，无任何I/O等待，符合死循环特征。

### 修复措施

立即终止问题进程以释放数据库连接资源，并修复存储过程逻辑错误。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%CALL problematic_proc%' AND state='active' AND now()-query_start > interval '5 minutes';` 批量终止所有陷入死循环的会话。
- 通知开发团队修复存储过程problematic_proc中的循环逻辑缺陷，并安排紧急上线。
- 建议在存储过程中增加循环次数上限或超时控制，并加强代码评审和测试。
