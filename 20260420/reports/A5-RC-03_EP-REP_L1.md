# 容灾倒换演练因归档失败导致备集群数据落后，复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `scp %p standby_host:/gaussdb/archive/%f`
  - `synchronous_standby_names` = `standby1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-03** → **OB-037**: 容灾备集群在追赶主集群数据时，由于网络闪断导致WAL归档到备集群的远程路径失败，归档进程持续报错，无法将主集群产生的WAL日志成功传输到备集群。
- **OB-037** → **OB-034**: 归档命令持续失败，导致备集群无法获取主集群最新的WAL日志进行回放，备集群的replay_lsn停滞不前，而主集群的sent_lsn持续增长，因此主备复制延迟（sent_lsn - replay_lsn）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟持续升高，已超过设定的10分钟阈值。告警信息显示备库的replay_lsn增长缓慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态和WAL发送情况。

**观察到的现象**: OB-034, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.replication_slots;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(archive|ERROR|FATAL)'
```

**关键发现**: pg_stat_replication视图显示备库状态为'streaming'，但replay_lsn与sent_lsn差距巨大且持续扩大。检查日志发现大量关于归档命令执行失败的ERROR日志，提示'scp: Connection timed out'。

**考虑的假设**: A5-RC-01, E1-RC-02
**排除的假设**: A5-RC-01 (容灾网络中断致数据未同步)：虽然归档失败与网络有关，但主备间的流复制连接（pg_stat_replication显示为streaming）是正常的，说明主备网络层TCP连接未中断，问题更聚焦于归档路径的网络或配置。, E1-RC-02 (备库I/O能力不足)：检查备库系统监控，未发现磁盘I/O等待高或磁盘使用率饱和的情况，排除备库自身I/O瓶颈。

### 根因确认 [T+15m]

进一步排查归档失败的根本原因。检查主库归档配置和网络连通性。

**确认根因**: A5-RC-03
**证据**: 1. 执行 `ping standby_host` 和 `ssh standby_host` 测试，发现到备库归档目标主机的SSH连接间歇性超时，但ICMP ping基本正常，表明网络存在不稳定或防火墙策略问题，影响了scp命令。2. 检查备库归档目录 `/gaussdb/archive/`，发现最近1小时的WAL文件缺失，与主库日志中归档失败的时间点吻合。3. 综合判断，由于归档网络不稳定，导致主库产生的WAL日志无法持续归档到备库指定路径。在计划进行容灾倒换演练前的数据追赶阶段，备库因缺少这部分WAL日志而无法追齐主库数据，表现为复制延迟持续升高。这正是‘备集群数据未追齐主集群’的典型场景。

### 修复措施

修复网络问题并重新同步数据。

**修复操作**:

- 协调网络团队，修复主库到备库归档主机（standby_host）之间SSH/SCP端口的网络稳定性问题。
- 网络修复后，手动执行归档命令测试：`scp /gaussdb/data/pg_xlog/0000000100000001000000AB standby_host:/gaussdb/archive/`，确认成功。
- 观察主库日志，确认归档ERROR日志消失，归档恢复正常。
- 监控 `pg_stat_replication` 视图，确认备库的replay_lsn开始追赶sent_lsn，复制延迟逐渐降低并恢复正常。
- 建议后续将archive_command配置为具有重试机制的脚本，增强对临时网络故障的容忍度。
