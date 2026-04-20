# 长事务阻塞CM状态查询导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-02 — 长事务未提交持续占用资源 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `max_connections` = `5000`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-02 | RC | 长事务未提交持续占用资源 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-02** → **OB-010**: 一个未提交的长事务持有了对关键系统表（如pg_database）的AccessExclusiveLock，阻塞了所有后续需要访问该表的连接请求，导致大量会话进入锁等待状态。
- **OB-010** → **OB-041**: 集群管理器（CM）的监控进程（如cm_agent）需要定期查询数据库状态以更新集群视图，该查询同样被长事务持有的锁阻塞。CM因无法获取所有DN的有效状态信息，判定集群状态异常，触发集群状态切换至不可用。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到告警，显示GaussDB集群状态为'不可用'。业务应用反馈所有数据库连接均失败，报错'无法连接到服务器'。通过cm_ctl工具查询集群状态，确认集群已进入不可用状态。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群管理器（CM）日志和数据库节点（DN）进程状态。使用cm_ctl query命令发现CM本身进程正常，但状态显示异常。尝试连接任一CN节点均失败。转而通过操作系统层面直接登录到其中一个DN主机，尝试使用gsql以本地方式连接该DN实例。

**观察到的现象**: OB-005

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ps aux | grep gaussdb
```

```sql
gsql -p 15400 -d postgres -U omm -c "SELECT 1;"
```

**关键发现**: cm_ctl显示集群状态为'Unavailable'。gsql本地连接成功，但执行简单查询（SELECT 1）也长时间挂起无返回。这表明问题可能出在数据库内部，而非网络或进程崩溃。

**考虑的假设**: A4-RC-01, A1-RC-01, A6-RC-05
**排除的假设**: A4-RC-01 (CN进程OOM崩溃)：所有CN进程均存在且CPU/内存使用正常。, A1-RC-01 (DN内存突增)：通过top命令检查，DN进程内存稳定，无OOM迹象。, A6-RC-05 (线程池耗尽)：查询dbe_perf.thread_wait_status显示大量线程处于等待状态，而非活跃运行耗尽池子。

### 根因确认 [T+15m]

怀疑数据库内部存在锁竞争。查询当前锁等待和活动事务信息。

**确认根因**: A6-RC-02
**证据**: 执行查询：SELECT pg_blocking_pids(pid), state, query, xact_start, now()-xact_start AS duration FROM pg_stat_activity WHERE state = 'active'; 发现一个后端进程（pid 12345）的xact_start在2小时前，其查询为一个未提交的批量UPDATE操作，且该进程阻塞了大量其他进程。进一步查询：SELECT locktype, relation::regclass, mode, granted FROM pg_locks WHERE pid = 12345 AND mode LIKE '%ExclusiveLock%'; 显示该进程持有了对pg_database表的AccessExclusiveLock。CM的监控查询需要读取pg_database，因此被该锁阻塞，导致集群状态无法更新，进而触发集群不可用。

### 修复措施

终止阻塞源头——长事务进程，恢复集群可用性。并制定规范防止 recurrence。

**修复操作**:

- 1. 使用超级用户权限，在问题DN上执行：SELECT pg_terminate_backend(12345);
- 2. 确认锁被释放：SELECT * FROM pg_locks WHERE pid = 12345;
- 3. 观察cm_ctl query状态，集群在1分钟内自动恢复为'Normal'。
- 4. 事后分析：与应用团队沟通，该批量UPDATE操作未设置事务提交点，且因网络问题客户端异常断开导致事务未提交。后续优化：a) 为批量操作设置子事务或分批次提交。b) 在数据库层面设置 idle_in_transaction_session_timeout 参数，自动终止空闲过长的交易。
