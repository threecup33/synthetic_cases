# 内核bug导致工作线程卡死引发线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_attr` = `'16,2,(nobind)'`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-03** → **OB-005**: 数据库工作线程（backend process）因内核bug在执行某个系统调用（如futex、poll）时被永久阻塞，无法响应中断或超时，导致其正在执行的SQL语句状态持续为‘running’，但没有任何进展。
- **OB-005** → **OB-014**: 多个工作线程因系统调用卡住而无法释放，导致线程池中可用的工作线程数持续减少。新的客户端连接请求到达时，因没有空闲线程处理，只能进入等待队列，造成队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库连接池队列积压，大量应用连接超时。通过gsql连接数据库时响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，检查线程池状态和活动会话。

**观察到的现象**: OB-005, OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

**关键发现**: threadpool_status显示活跃线程数达到配置上限（16），且队列中有大量等待连接。pg_stat_activity中发现有超过10个会话状态为‘active’，但query_start时间已过去数十分钟，查询语句为简单的SELECT或UPDATE，理论上应在秒级完成。

**考虑的假设**: B2-RC-01, B4-RC-02, A6-RC-05
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：检查pg_locks和pg_stat_activity的wait_event字段，未发现锁等待。, B4-RC-02（大量慢查询长期占用线程）：检查长时间‘active’会话的查询，均为简单语句，且通过EXPLAIN分析执行计划正常，非慢查询。, A6-RC-05（线程池耗尽新请求无法处理）：这是结果而非根因，需要找到线程无法释放的原因。

### 根因确认 [T+25m]

对卡住的数据库进程进行深入分析，定位到内核级阻塞。

**确认根因**: A6-RC-03
**证据**: 1. 对其中一个长时间‘active’的数据库进程PID（如1234）执行strace -p 1234，发现进程卡在futex系统调用上，状态为FUTEX_WAIT，且长时间无返回。
2. 检查系统日志（/var/log/messages），发现同一时间段内核有相关警告信息（可能与特定内核版本下的futex实现bug相关）。
3. 尝试向该进程发送SIGINT或SIGTERM信号，进程无响应，确认其在内核态被深度挂起，符合‘内核bug致进程卡在系统调用’的特征。多个工作线程因此‘僵尸化’，无法处理新请求也无法被回收。

### 修复措施

强制终止卡死的进程并考虑系统层修复。

**修复操作**:

- 使用 kill -9 <pid> 强制终止所有处于卡死状态的数据库后台进程。
- 进程终止后，观察线程池状态恢复，队列积压消除，应用连接恢复正常。
- 记录受影响的内核版本号，并计划在维护窗口升级内核至已修复该bug的版本。
- 作为临时规避措施，增加监控对长时间‘active’且无CPU消耗的会话进行告警。
