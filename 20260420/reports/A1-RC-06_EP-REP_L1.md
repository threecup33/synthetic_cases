# 内存配置超限触发OOM Killer导致主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `1GB`
  - `max_connections` = `100`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: shared_buffers与work_mem配置值之和远超物理内存，导致数据库进程启动后，其常驻内存（shared_buffers）与动态内存（work_mem）需求总和超出操作系统可用内存。当并发查询消耗work_mem时，系统内存耗尽，触发OOM Killer强制终止进程以释放内存。
- **OB-019** → **OB-034**: OOM Killer杀死了主DN的wal sender进程或备DN的wal receiver进程，导致主备之间的WAL流传输中断。进程被杀死后，虽然会被CM（Cluster Manager）自动拉起，但进程重启和WAL流重建需要时间，期间备库无法接收和应用新的WAL日志，导致复制延迟持续累积并升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟量仍在不断增长。通过gsql连接备库查询dbe_perf.replication_stat，确认sent_lsn与replay_lsn差距持续扩大。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

首先检查主备网络和进程状态。使用cm_ctl query -Cv确认集群状态为Normal，但备库状态显示为“Need repair”。通过gsql在主库查询pg_stat_replication，发现对应备库的wal sender进程状态为‘startup’，且sent_lsn长时间未更新。检查备库的pg_log，发现wal receiver进程有频繁重启的记录，且系统日志（/var/log/messages）中存在关键条目："Out of memory: Killed process XXXX (gaussdb)"。

**观察到的现象**: OB-034, OB-019

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log
```

```sql
grep -i 'killed process' /var/log/messages
```

**关键发现**: 1. 集群状态正常但备库复制异常。2. 主库wal sender进程状态异常。3. 系统日志明确记录gaussdb进程被OOM Killer杀死。

**考虑的假设**: A1-RC-02, A1-RC-05, A1-RC-06
**排除的假设**: A1-RC-02（网络分区致多数派DN失联）：cm_ctl查询显示网络心跳正常，主备间IP可ping通，排除网络问题。, A1-RC-05（DN进程内存泄漏累积）：观察被杀死后新拉起的进程，其内存占用在短时间内（几分钟）就再次触发OOM，不符合泄漏缓慢累积的特征，更符合静态配置超限的特征。

### 根因确认 [T+15m]

聚焦于内存配置问题。检查数据库关键内存参数，并与服务器物理内存对比。计算潜在的最大内存消耗。

**确认根因**: A1-RC-06
**证据**: 服务器物理内存为48GB。数据库配置shared_buffers=32GB，work_mem=1GB，max_connections=100。理论上，仅shared_buffers和所有连接在最坏情况下占用的work_mem（100*1GB=100GB）就已远超物理内存。通过gsql查询‘show total_memory;’和‘show max_process_memory;’，确认静态配置的内存上限过高。系统日志中OOM Killer在数据库进程启动后不久、并发查询稍多时即被触发，直接印证了静态配置超限导致操作系统内存耗尽的根因。

### 修复措施

动态调整内存参数至安全范围，并重启数据库实例使配置生效。

**修复操作**:

- 使用gs_guc set命令在线调整work_mem参数：`gs_guc set -Z datanode -N all -I all -c "work_mem=64MB"`
- 考虑到shared_buffers过大是主要问题，计划在业务低峰期修改：`gs_guc set -Z datanode -N all -I all -c "shared_buffers=16GB"`
- 重启受影响的DN实例以使shared_buffers生效：`gs_ctl restart -D /gaussdb/data/db1 -Z datanode`
- 调整后监控复制延迟恢复正常，且系统日志未再出现OOM Killer记录。
