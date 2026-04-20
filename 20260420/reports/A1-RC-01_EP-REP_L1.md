# 主DN因内存突增被OOM Killer终止导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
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
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-01** → **OB-056**: 主DN上运行的批量分析任务消耗了大量work_mem，导致进程总内存使用量超过操作系统cgroup或物理内存限制，触发OOM Killer强制终止GaussDB主DN进程。
- **OB-056** → **OB-034**: 主DN进程异常退出后，集群管理组件（CM）会触发备DN升主流程。在新主DN启动并开始接受WAL流之前，备库的WAL接收和回放进程会暂时中断，导致sent_lsn与replay_lsn之间的差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟（replay_lag）持续升高，已超过5分钟阈值。告警信息显示sent_lsn与replay_lsn差距不断拉大。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先通过gsql连接主库，查询复制状态和WAL发送进程。发现无法连接主库。转而通过操作系统ssh登录主节点，检查GaussDB进程和集群状态。

**观察到的现象**: OB-056

**执行的命令**:

```sql
gsql -d postgres -h 192.168.1.10 -p 26000 -U omm -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
ssh omm@192.168.1.10 "ps aux | grep gaussdb | grep -v grep"
```

```sql
ssh omm@192.168.1.10 "cm_ctl query -Cvid"
```

```sql
ssh omm@192.168.1.10 "tail -100 /gaussdb/data/dn1/pg_log/postgresql-$(date +%Y-%m-%d).log"
```

**关键发现**: 1. 无法连接主库（192.168.1.10）。2. 主节点上无gaussdb进程。3. CM查询显示主DN状态为Down。4. 主DN日志最后几行显示进程被信号9（SIGKILL）终止，且之前有大量内存分配失败的警告。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-01
**排除的假设**: A1-RC-02：网络分区致多数派DN失联。排除原因：从备节点可以ping通主节点IP，网络连通性正常。, A1-RC-03：存储介质硬件故障。排除原因：检查操作系统dmesg及磁盘SMART信息，未发现硬件错误告警。

### 根因确认 [T+15m]

进一步分析主DN崩溃前的系统状态和数据库活动，定位内存消耗源头。

**确认根因**: A1-RC-01
**证据**: 1. 查询操作系统/var/log/messages，发现主DN进程崩溃前有内核OOM Killer日志，记录显示gaussdb进程因占用过多内存被终止。2. 分析主DN崩溃前最后时刻的活跃会话记录（从备库的dbe_perf.session_history或pg_log中的审计日志），发现有一个来自BI系统的复杂分析查询正在执行，该查询涉及多张大表的哈希连接和排序，预估需要大量work_mem。3. 结合当时并发连接数较高（接近max_connections），多个会话同时消耗work_mem，导致进程总内存需求远超物理内存上限。

### 修复措施

修复措施包括紧急恢复服务和长期优化。

**修复操作**:

- 1. 紧急恢复：通过cm_ctl手动启动原主DN，使其作为备库重新加入集群，追赶数据。
- 2. 参数调优：临时调低work_mem参数（例如从64MB降至32MB），并设置statement_mem限制单个查询内存。
- 3. 查询优化：与开发团队沟通，对触发问题的复杂分析查询进行优化，增加索引避免全表哈希连接，或改为分批处理。
- 4. 资源监控：增强对DN进程内存使用率的监控，设置预警阈值。
