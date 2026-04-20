# 主DN内存泄漏致进程退出引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-05** → **OB-056**: DN进程因内存泄漏导致其占用的内存持续增长，最终超出操作系统或数据库内部限制，触发OOM Killer或内部保护机制，导致进程被强制终止。
- **OB-056** → **OB-035**: 主DN进程异常退出，导致其负责向备库发送WAL日志的WAL sender进程也随之终止，主备之间的物理复制链路因此中断。
- **OB-035** → **OB-034**: WAL sender进程断开后，主库新产生的WAL日志无法发送到备库，备库的replay_lsn停止追赶主库的sent_lsn，复制延迟（sent_lsn - replay_lsn）开始持续增长。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（sent_lsn - replay_lsn）持续升高，已超过10GB，且延迟曲线呈直线上升趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，使用gsql检查复制状态和进程。首先确认主备连接状态，发现WAL sender进程已消失。检查主库日志，发现主DN进程曾异常退出并自动重启。

**观察到的现象**: OB-035, OB-056

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(FATAL|ERROR|terminating)'
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. `pg_stat_get_wal_senders` 视图查询结果为空，确认WAL sender进程不存在。2. 主库日志显示约在告警前2分钟，有日志 'FATAL:  terminating connection due to unexpected postmaster exit' 和 'LOG:  database system was interrupted; last known up at ...'，表明主DN进程曾异常终止并完成了重启。3. CM显示集群当前状态正常（主备角色已恢复），但备库状态显示为“Need repair”（需要修复）。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-05
**排除的假设**: A1-RC-02（网络分区）：备库网络连通性测试（ping, telnet 主库端口）正常，且如果是网络问题，WAL sender进程应处于‘startup’或‘catchup’状态，而非完全消失。, A1-RC-03（存储硬件故障）：检查主库磁盘SMART信息（smartctl -a /dev/sdX）无异常，且数据库重启后能正常服务，排除了持久性硬件故障。

### 根因确认 [T+25m]

聚焦于主DN进程异常退出的原因。检查操作系统日志（/var/log/messages）和数据库在异常退出前的内存监控历史数据。

**确认根因**: A1-RC-05
**证据**: 1. 操作系统日志显示在数据库进程退出前一刻，有内核日志 'Out of memory: Killed process [postgres]'。2. 调取历史监控，发现主DN进程的常驻内存集（RSS）在故障发生前一周内呈现缓慢但持续的增长趋势，从初始的15GB逐渐增长至接近物理内存上限32GB，期间业务负载平稳。3. 重启后，该进程的RSS又从头开始缓慢增长。这种模式强烈指向应用程序（DN进程）存在内存泄漏，而非业务负载突增（A1-RC-01）或静态配置过高（A1-RC-06）。

### 修复措施

1. 短期：重启主库DN进程以释放泄漏的内存，并重建主备复制关系（执行gs_ctl build）。2. 长期：将监控到的内存增长趋势和OOM事件反馈给研发团队，定位并修复DN进程中的内存泄漏代码。同时，临时调高服务器物理内存或设置更激进的内存告警阈值，为修复争取时间。

**修复操作**:

- gs_ctl restart -D /gaussdb/data/db1 -M primary
- 在备库执行: gs_ctl build -D /gaussdb/data/db2 -b full -M standby
- 部署更细粒度的数据库进程内存监控，跟踪RSS和PSS变化。
