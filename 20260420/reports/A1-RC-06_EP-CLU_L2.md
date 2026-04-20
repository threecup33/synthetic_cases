# 静态内存配置超限致DN进程OOM，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `64GB`
  - `work_mem` = `2GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: shared_buffers和work_mem配置值之和超过了物理内存总量，导致数据库进程启动后，操作系统无法为其分配足够的常驻内存。当进程尝试申请更多内存（如执行复杂查询）时，系统内存耗尽，触发OOM Killer强制终止进程以回收内存。
- **OB-019** → **OB-040**: OOM Killer强制终止了主DN的gaussdb进程。集群管理器（CM）通过心跳检测发现主DN进程消失，连续多次心跳超时后，CM判定该DN节点下线，并更新集群状态。
- **OB-040** → **OB-041**: 在分布式架构中，多数派DN下线（本例中因配置错误导致主DN被OOM Killer杀死，且备DN因同样配置无法正常启动）导致集群无法满足多数派存活的要求，CM将集群状态置为不可用（Unavailable），所有CN节点拒绝新的客户端连接和查询请求。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。应用侧反馈所有数据库连接均失败，业务完全中断。通过gsql尝试连接任意CN节点均被拒绝，提示“FATAL: The cluster is unavailable.”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先通过集群管理工具检查集群整体状态。发现CM报告多数派DN（2个）已下线，集群因不满足多数派存活条件进入不可用状态。进一步检查具体DN节点的状态和日志。

**观察到的现象**: OB-040, OB-019

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl查询显示DN1和DN2状态均为“Down”。检查DN1（原主DN）的日志，发现大量“Out of memory”日志条目，紧接着是进程终止记录。系统日志（/var/log/messages）显示在相近时间点，OOM Killer杀死了gaussdb进程。DN2（备DN）的日志显示其启动过程中因内存分配失败而启动失败。

**考虑的假设**: A1-RC-01, A1-RC-05, A1-RC-06
**排除的假设**: A1-RC-01 (DN工作负载内存突增超出上限)：排查时集群已不可用，无活跃查询。通过历史监控未发现故障前有异常的内存使用率陡增。, A1-RC-05 (DN进程内存泄漏累积)：日志显示进程是在启动后不久或执行简单查询时被OOM，而非长时间运行后累积性增长。检查其他正常时期的监控，内存使用曲线平稳。

### 根因确认 [T+25m]

怀疑是静态内存配置问题。登录到一台DN主机，检查物理内存和数据库内存相关参数配置。计算配置的内存总量。

**执行的命令**:

```sql
free -g
```

```sql
gsql -p 26000 -d postgres -c "SELECT name, setting FROM pg_settings WHERE name IN ('shared_buffers', 'work_mem', 'max_connections');"
```

```sql
gsql -p 26000 -d postgres -c "SELECT (setting::bigint/1024/1024) as shared_buffers_mb FROM pg_settings WHERE name='shared_buffers';"
```

```sql
gsql -p 26000 -d postgres -c "SELECT (setting::bigint/1024) as work_mem_kb FROM pg_settings WHERE name='work_mem';"
```

**确认根因**: A1-RC-06
**证据**: 主机物理内存为64GB。数据库参数配置为：shared_buffers='64GB'，work_mem='2GB'，max_connections=1000。仅shared_buffers一项就试图独占全部物理内存，未给操作系统、其他进程以及每个连接可能使用的work_mem预留空间。理论上最大work_mem使用量可达1000*2GB=2TB，远超物理内存。此错误配置导致数据库进程启动时或连接执行排序/哈希操作时，极易触发系统级OOM。

### 修复措施

紧急调整内存参数配置，重启DN进程恢复集群。

**修复操作**:

- 1. 修改所有DN节点的postgresql.conf文件：将shared_buffers调整为物理内存的25%（16GB），将work_mem调整为16MB。
- 2. 使用cm_ctl命令依次启动下线的DN节点：`cm_ctl start -n dn1`，`cm_ctl start -n dn2`。
- 3. 观察CM状态，确认所有DN节点启动成功并建立主备关系。
- 4. 集群状态自动恢复为“Normal”，CN节点开始接受连接。
- 5. 制定参数审核流程，防止类似静态配置超限问题再次发生。
