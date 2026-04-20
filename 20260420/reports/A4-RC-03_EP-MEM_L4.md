# 分布式集群CN-DN网络中断与work_mem过大共同触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `256MB`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-03** → **OB-039**: CN与DN之间的网络连接中断，导致CN无法向DN发送心跳包，CM组件检测到心跳超时。
- **OB-039** → **OB-040**: CM（Cluster Manager）连续检测到多个DN节点心跳超时，根据集群仲裁规则，判定这些DN节点下线。
- **OB-040** → **OB-043**: 由于多个DN节点被判定下线，集群无法维持多数派，自动进入降级运行状态，只读或部分功能受限。
- **OB-043** → **OB-004**: 集群降级后，CN无法将查询分发到所有DN，部分查询需要等待或重试，导致整体查询响应时间升高。
- **OB-004** → **OB-005**: 部分查询因等待不可达的DN响应或重试，在pg_stat_activity中长时间处于‘active’状态，表现为语句长时间running无进展。
- **C2-RC-02** → **OB-018**: work_mem参数配置过大，导致并发执行的复杂查询（如排序、哈希连接）在内存中分配大量工作内存，这些查询长时间占用连接线程，表现为大量active查询。
- **OB-005** → **OB-018**: 大量因集群降级而卡住的查询持续占用数据库连接，导致pg_stat_activity中active会话数居高不下。
- **OB-018** → **OB-019**: 大量长时间运行的active查询（一部分因网络中断卡住，一部分因work_mem过大而消耗内存）累积消耗大量内存，最终触发操作系统OOM Killer，杀死占用内存最多的进程（可能是CN进程或其他进程）。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-019
- 排除证据: 检查操作系统日志（/var/log/messages），发现OOM Killer杀死的进程是`gs_ctl`和几个业务进程，并非CN主进程`gaussdb`。同时，使用`ps aux | grep gaussdb`确认CN进程仍在运行，只是响应缓慢。这表明OOM是结果而非CN崩溃的起因。

### 假设 2: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-005, OB-024, OB-025
- 排除证据: 使用`df -h`检查CN节点数据目录和WAL目录（`pg_xlog`）所在磁盘，使用率均低于70%。查询`dbe_perf.replication_status`和CN的`pg_log`，未发现WAL写入错误或‘could not write to log’相关日志。磁盘空间充足，排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发OOM告警，显示数据库节点（CN）所在服务器的可用内存急剧下降并触发OOM Killer。同时，业务侧反馈所有查询响应极慢或超时。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录告警的CN节点，首先检查系统状态和数据库进程。

**观察到的现象**: OB-019, OB-020, OB-043

**执行的命令**:

```sql
dmesg | grep -i kill
```

```sql
ps aux | grep gaussdb
```

```sql
free -h
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. `dmesg`显示OOM Killer杀死了`gs_ctl`和几个Java进程。2. `gaussdb`主进程仍在运行。3. 系统剩余内存几乎为0，swap使用率开始上升(OB-020)。4. `cm_ctl query`显示集群状态为‘Degraded’（降级）。

**考虑的假设**: A4-RC-01, A4-RC-02
**排除的假设**: A4-RC-01：OOM杀死的不是CN主进程；A4-RC-02：磁盘空间充足，无WAL写入错误日志。

### 排查过程 [T+15m]

聚焦于集群降级原因和数据库内部状态。检查CM日志和数据库活动会话。

**观察到的现象**: OB-039, OB-005, OB-018

**执行的命令**:

```sql
tail -100 /var/log/cm/cm_agent.log
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND wait_event_type IS NULL;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT nodename, state FROM pgxc_node;"
```

**关键发现**: 1. CM日志显示连续报错‘DN heartbeat timeout’ for DN6001 and DN6002 (OB-039)。2. `session_stat_activity`显示大量(>200)active查询，且很多执行时间超过300秒(OB-005, OB-018)。3. `pgxc_node`显示DN6001和DN6002状态为‘Unknown’。

**考虑的假设**: A4-RC-03

### 排查过程 [T+25m]

深入分析卡住查询的内存使用和网络连通性。

**观察到的现象**: OB-004

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT query, pid, query_start, now()-query_start as duration, memory_mbytes FROM dbe_perf.session_memory_detail ORDER BY memory_mbytes DESC LIMIT 10;"
```

```sql
ping -c 5 <DN6001_IP>
```

```sql
ssh <DN6001_IP> 'systemctl status gaussdb'
```

**关键发现**: 1. 内存消耗最高的几个查询都是涉及大表排序和哈希连接的复杂查询，单个会话内存占用超过500MB。2. 从CN无法ping通DN6001和DN6002的IP。3. SSH到DN节点检查，发现DN进程运行正常。确认是CN与这两个DN之间的网络链路中断。

**考虑的假设**: C2-RC-02

### 根因确认 [T+35m]

综合所有证据，确认根本原因。

**确认根因**: A4-RC-03, C2-RC-02
**证据**: 1. **网络中断 (A4-RC-03)**：CN与两个DN节点网络不通，导致CM心跳超时(OB-039)，DN被标记下线(OB-040)，集群进入降级状态(OB-043)。这导致发往这些DN的查询被挂起(OB-005)，占用大量连接。2. **内存配置不当 (C2-RC-02)**：`work_mem`设置为256MB，在高并发下，多个复杂查询同时执行，各自申请大量工作内存，导致CN节点总内存需求激增。网络中断造成的查询堆积加剧了并发数。两个根因共同导致大量active会话消耗完系统内存，最终触发OOM Killer(OB-019)。

### 修复措施

实施修复措施，恢复服务并优化配置。

**修复操作**:

- 1. 紧急联系网络团队修复CN与DN6001、DN6002之间的网络链路。
- 2. 链路恢复后，使用`cm_ctl switchover`或等待CM自动恢复，将DN重新加入集群。
- 3. 在业务低峰期，动态调整CN的`work_mem`参数至更合理的值（如64MB）：`gs_guc reload -Z coordinator -N all -I all -c 'work_mem=64MB'`。
- 4. 优化引发大内存消耗的SQL语句，增加索引避免全表排序。
- 5. 设置会话级`statement_mem`限制，并加强网络链路监控。
