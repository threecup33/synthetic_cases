# 主DN内存泄漏导致进程反复崩溃，引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-05** → **OB-056**: DN进程因内存泄漏导致其占用的内存持续增长，最终超出操作系统或数据库进程的内存限制，触发OOM Killer或进程内部保护机制，导致DN进程被强制终止。
- **OB-056** → **OB-034**: 主DN进程异常退出后，集群管理组件（CM）会触发备DN接管流程。在备DN完成启动、数据恢复并开始提供服务的这段时间内，主备复制链路中断，WAL日志无法发送和回放，导致复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟持续升高，已超过设定的10分钟阈值。告警信息显示备库的 replay_lsn 落后于主库的 sent_lsn 且差距在不断扩大。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录备库，通过gsql连接检查复制状态。发现WAL sender进程状态异常，备库长时间收不到新的WAL日志。

**观察到的现象**: OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: pg_stat_replication视图显示主库的WAL sender进程状态为 'startup' 或记录为空，sent_lsn长时间未更新。备库的pg_current_xlog_replay_location()也停滞不前。

**考虑的假设**: E1-RC-01, E1-RC-03, A1-RC-05
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟): 检查主备节点间网络带宽使用率（通过sar -n DEV）和延迟（ping），均处于正常水平，未发现瓶颈。, E1-RC-03 (大事务致WAL日志量突增): 查询主库当前活动事务（pg_stat_activity）和历史WAL生成速率（pg_stat_bgwriter），未发现异常大的事务或WAL生成尖峰。

### 根因确认 [T+15m]

转向检查主库状态。通过集群管理工具cm_ctl查询主DN状态，发现主DN状态为“Down”。检查主DN的日志文件（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log）。

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log | grep -E "FATAL|ERROR|terminating|OOM"
```

**确认根因**: A1-RC-05
**证据**: 在主DN的日志中发现周期性出现的“FATAL:  terminating connection due to out of memory”错误，以及进程异常退出的记录。进一步分析操作系统日志（/var/log/messages），发现内核日志中有OOM Killer杀死gaussdb进程的记录。结合监控历史数据，发现主DN进程的RSS内存使用量在每次崩溃前都呈现缓慢但持续的增长趋势，在达到约30GB（接近max_process_memory配置）后进程崩溃，符合内存泄漏的特征。

### 修复措施

1. 短期恢复：通过cm_ctl手动启动主DN进程，恢复服务。由于内存泄漏问题仍在，需安排重启窗口。
2. 根因修复：分析内存泄漏点。通过GaussDB提供的内存上下文监控视图，定位到某个自定义函数或特定业务查询执行后，其申请的内存上下文未正确释放。修复应用代码或数据库函数中的内存管理逻辑。
3. 预防措施：调整监控，增加对DN进程内存使用增长趋势的告警；在修复代码前，临时设置crontab任务，在业务低峰期定期重启主DN以释放累积的泄漏内存。

**修复操作**:

- cm_ctl start -n 1 -D /data/gaussdb/data/dn1
- gsql -d postgres -c "SELECT * FROM dbe_perf.memory_context_detail WHERE totalsize > 104857600 ORDER BY totalsize DESC LIMIT 10;" 用于定位大内存上下文
- 部署修复后的应用程序版本或数据库函数
- 增加对进程RSS内存的增长率监控告警
