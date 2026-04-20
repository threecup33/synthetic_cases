# 备库WAL回放进程因内核bug卡在futex调用导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `synchronous_commit` = `on`
  - `wal_level` = `hot_standby`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，由于一个罕见的条件竞争bug，导致备库的WAL回放进程（walsender或startup）在执行futex_wait系统调用时陷入死循环，进程状态持续为S（睡眠），但内核调度器仍将其计入可运行队列，导致其持续消耗CPU时间片。
- **OB-047** → **OB-016**: 多个备库的WAL回放进程同时陷入此bug，导致这些进程在系统调用层面空转，持续占用CPU资源。由于进程并未真正退出或进入I/O等待，操作系统调度器将其视为活跃进程，其CPU使用率累加导致整个节点的系统CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库节点（Standby-1, Standby-2）的系统CPU使用率持续超过95%，持续时间超过15分钟。主库（Primary）CPU使用率正常（约30%）。业务反馈从备库读取的查询响应时间变慢（OB-004）。

**观察到的现象**: OB-016, OB-004

### 排查过程 [T+10m]

登录到备库节点，使用top命令确认CPU使用率情况。发现用户态CPU（us）和系统态CPU（sy）都很高。使用gsql连接本地数据库，查询dbe_perf.session_stat视图，发现大量活跃会话状态为‘active’，但执行的SQL都很简单。使用gs_ctl query命令确认备库状态为‘streaming’，但复制延迟（replay_lag）在缓慢增长（OB-034）。初步怀疑是大量并发查询或锁等待。

**观察到的现象**: OB-018, OB-034

**执行的命令**:

```sql
top -c
```

```sql
gsql -d postgres -c "SELECT pid, query, state FROM dbe_perf.session_stat WHERE state='active' LIMIT 10;"
```

```sql
gs_ctl query -D /gaussdb/data/db1
```

**关键发现**: top显示多个名为‘gaussdb’的进程占用高CPU。dbe_perf.session_stat显示查询多为简单SELECT，不匹配高CPU特征。gs_ctl query显示备库状态正常但replay_lag在增加。

**考虑的假设**: C1-RC-02, B1-RC-10, B2-RC-02
**排除的假设**: C1-RC-02（高并发短查询）：通过分析dbe_perf.session_stat，活跃查询数量与CPU消耗不匹配，且查询本身不复杂。, B1-RC-10（连接数过高）：当前连接数远未达到max_connections上限。, B2-RC-02（存储I/O排队）：使用iostat检查，磁盘I/O等待率（await）正常，排除I/O瓶颈。

### 根因确认 [T+25m]

使用strace工具对高CPU的gaussdb进程进行跟踪。发现多个进程（PID为 12345, 12346）反复卡在同一个系统调用上，状态无进展。结合进程名和堆栈信息，确认这些进程是负责WAL回放的进程。检查系统日志（/var/log/messages）发现有关futex的警告信息。同时，在开源社区issue中搜索到匹配当前openGauss版本和内核版本的一个已知bug报告，描述现象完全一致。

**执行的命令**:

```sql
strace -p 12345 -c
```

```sql
gstack 12345
```

```sql
grep -i futex /var/log/messages
```

**确认根因**: A6-RC-03
**证据**: 1. strace输出显示进程12345在‘futex(0x7f8a1b3b79d0, FUTEX_WAIT, 12346, NULL)’系统调用上耗时100%，且无返回。2. 多个备库节点的WAL回放进程表现出相同症状。3. 与开源社区公开的已知bug（ID: OG-XXXXX）描述的现象、内核版本、数据库版本完全吻合，确认为内核竞争条件导致的进程hang住。

### 修复措施

由于是内核级bug，临时解决方案是重启受影响的备库进程。长期解决方案是应用官方提供的补丁或升级数据库版本。

**修复操作**:

- 在主库上执行‘gs_ctl kill -D /gaussdb/data/db1 -m fast’重启备库（Standby-1）。
- 观察重启后备库CPU使用率恢复正常，复制延迟逐渐追平。
- 对另一个备库（Standby-2）执行相同操作。
- 联系华为/openGauss社区，获取针对该内核bug的补丁，并安排在维护窗口应用。
- 更新运维知识库，记录该bug的症状和应对措施。
