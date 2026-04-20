# 备DN内核bug致回放进程卡住，引发主DN线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2,(cpubindinfo:0-15)'`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，由于一个罕见的竞态条件，导致备DN的回放进程在执行pread系统调用时陷入无限等待状态，无法返回。
- **OB-047** → **OB-005**: 备DN的WAL回放进程（walsender或startup进程）卡在系统调用，导致其负责的所有回放任务停滞。这些回放任务在pg_stat_activity中显示为长时间running状态，但没有任何CPU和I/O消耗。
- **OB-005** → **OB-014**: 由于备DN的回放进程卡住，导致主DN发送的WAL日志无法被及时消费，主备复制延迟持续增长。主DN上大量需要等待备DN确认的会话（如设置了synchronous_commit=on的会话）被阻塞，这些会话长期占用线程池中的工作线程，导致新连接请求无法获取线程，在队列中积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，主数据库节点（Primary）的线程池队列积压严重，大量应用连接请求超时或被拒绝。通过gsql连接数据库执行简单查询也异常缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先登录主节点，检查数据库状态和活动会话。发现大量会话状态为‘active’，但执行时间（query_start）已过去数分钟，查询语句却非常简单（如‘SELECT 1’）。同时，检查备节点（Standby）状态，发现其回放进程存在但复制延迟巨大。

**观察到的现象**: OB-005, OB-034

**执行的命令**:

```sql
gsql -p 5432 -c "SELECT pid, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -p 5432 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
ssh standby_node 'gs_ctl query -D /gaussdb/data/dn1'
```

**关键发现**: 1. 主节点pg_stat_activity中有数十个会话，状态为active，执行时间超过300秒，查询内容为‘SELECT 1’。2. pg_stat_replication显示备节点状态为‘async’（因延迟过大自动降级？），但sent_lsn与replay_lsn差距极大且长时间未变化。3. 主备数据库进程均显示在运行。

**考虑的假设**: B4-RC-02, B4-RC-04, A6-RC-05
**排除的假设**: B4-RC-02（大量慢查询）: 卡住的会话查询是‘SELECT 1’，并非慢查询。, B4-RC-04（连接数超限）: 当前连接数远未达到max_connections或线程池配置上限。, A6-RC-05（线程池耗尽）: 这是现象而非根因，需要找到线程被谁占用。

### 根因确认 [T+25m]

怀疑问题出在备节点的回放进程。登录备节点，对疑似卡住的WAL回放进程进行strace跟踪，发现其卡在一个特定的系统调用上。结合内核日志和进程堆栈，定位到是一个已知的内核bug。

**确认根因**: A6-RC-03
**证据**: 1. 在备节点执行 `strace -p <startup_pid>`，输出显示进程反复尝试 `pread64` 某个WAL文件描述符，但每次调用都立即返回EAGAIN，陷入死循环。2. 检查 `/gaussdb/data/dn1/pg_log/postgresql-*.log`，发现此前有关于‘WAL segment recycling’的警告信息。3. 对比官方已知bug列表，确认该现象与某个特定版本（openGauss 5.0.0）在极端并发下处理WAL段文件回收时的内核缺陷描述完全一致。

### 修复措施

由于是内核bug，临时解决方案是重启备DN进程。长期方案是升级数据库版本至已修复该问题的补丁版本。

**修复操作**:

- 在备节点执行 `gs_ctl restart -D /gaussdb/data/dn1 -M standby` 重启备DN。
- 监控主备复制延迟，确认延迟迅速下降并恢复正常同步。
- 主节点上积压的会话因等待解除而陆续完成，线程池队列清空。
- 向运维团队申请数据库版本升级窗口，计划升级至 openGauss 5.0.3 或更高版本。
