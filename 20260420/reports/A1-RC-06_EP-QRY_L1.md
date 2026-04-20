# 静态内存配置超限致DN进程被OOM Killer杀死引发查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `64GB`
  - `work_mem` = `1GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: shared_buffers和work_mem配置值之和远超物理内存总量，导致数据库进程启动后，其常驻内存（RSS）迅速超过系统可用内存，触发Linux内核的OOM Killer机制，强制终止数据库进程以释放内存。
- **OB-019** → **OB-004**: OOM Killer强制终止了主DN进程，导致集群短暂失去主节点。虽然CM（Cluster Manager）会尝试触发备DN接管，但在接管完成前，客户端连接请求无法得到处理，表现为查询超时和响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务查询出现超时，平均响应时间从正常的几十毫秒飙升至数秒。DBA通过gsql连接数据库执行简单查询（如 SELECT 1;）也出现明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查集群状态和数据库活动会话。发现主DN（node1）的gsql连接非常缓慢，但备DN（node2, node3）状态正常。通过CM工具检查集群状态，发现主DN状态异常。

**观察到的现象**: OB-043, OB-019

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h node1 -p 26000 -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
ssh node1 "tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log"
```

**关键发现**: 1. cm_ctl显示集群状态为“Degraded”，主DN（node1）状态为“Down”。2. 尝试连接node1的gsql命令超时。3. 查看node1的数据库日志，发现关键信息：`LOG: server process (PID 12345) was terminated by signal 9: Killed` 以及内核日志中对应的OOM Killer记录 `oom-kill:constraint=CONSTRAINT_MEMCG ... killed process 12345 (gaussdb)`。

**考虑的假设**: A1-RC-01, A1-RC-05, A1-RC-06
**排除的假设**: A1-RC-01 (DN工作负载内存突增超出上限): 排除。日志显示进程在启动后不久即被杀死，并非在业务高峰运行期间。检查系统监控，在进程被杀前，系统内存使用率已接近100%。, A1-RC-05 (DN进程内存泄漏累积): 排除。进程是全新启动后很快被杀死，没有长时间运行积累内存泄漏的条件。

### 根因确认 [T+15m]

DBA登录node1主机，检查系统内存和数据库内存配置。计算数据库进程的预期内存占用。

**确认根因**: A1-RC-06
**证据**: 1. 主机物理内存为64GB。2. 检查postgresql.conf配置：`shared_buffers = 64GB`, `work_mem = 1GB`, `max_connections = 1000`。3. 估算静态内存需求：仅shared_buffers一项就试图独占全部物理内存（64GB）。work_mem是会话级参数，在最大连接数下可能申请高达1TB的内存，远超物理内存。这种配置导致gaussdb进程一启动，其常驻内存（RSS）就试图占用远超系统可用内存的空间，立即触发OOM Killer。

### 修复措施

调整数据库内存参数，重启DN进程，并验证集群恢复。

**修复操作**:

- 在node1上修改postgresql.conf: `shared_buffers = 16GB` (约为物理内存的1/4), `work_mem = 64MB`。
- 使用`gs_ctl restart -D /gaussdb/data/db1`重启node1的DN进程。
- 通过`cm_ctl switchover -n node1`或等待CM自动将node1重新加入集群作为备库。
- 观察应用监控，确认查询响应时间恢复正常。
- 制定参数审核流程，避免静态内存配置超过物理内存的70%。
