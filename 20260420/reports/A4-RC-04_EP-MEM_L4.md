# CN节点max_connections配置错误与突发高并发共同触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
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
  - `max_connections` = `10000`
  - `max_thread_num` = `1024`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-04** → **OB-018**: CN节点上 max_connections 参数被误设为远高于系统处理能力的值（如10000），导致应用瞬间建立大量连接并提交查询，pg_stat_activity 视图显示大量 active 状态的会话。
- **B1-RC-10** → **OB-018**: 业务应用因突发流量或连接池配置不当，同时向数据库发起远超正常水平的连接请求和查询，导致 pg_stat_activity 中活跃会话数激增。
- **OB-018** → **OB-015**: 大量活跃查询需要线程处理，而 GaussDB 线程池的 max_thread_num 配置有限，导致活跃线程数迅速达到上限，无法为新的查询分配执行线程。
- **OB-015** → **OB-014**: 由于活跃线程数已达上限，新到达的查询请求无法立即获得执行线程，只能在线程池队列中等待，造成队列积压。
- **OB-014** → **OB-016**: 大量积压的查询请求和正在执行的查询持续消耗CPU资源进行解析、优化和执行，导致系统CPU使用率持续处于高位。
- **OB-016** → **OB-022**: 高CPU使用率通常伴随高内存分配请求。大量并发查询（特别是涉及排序、hash join的查询）会申请大量 work_mem 等动态内存，导致 GaussDB 进程的“其他内存”（非 shared_buffers）使用率急剧升高。
- **OB-022** → **OB-020**: 当 GaussDB 进程的私有内存消耗持续增长，挤占大量物理内存时，操作系统开始将部分不活跃的内存页交换（swap）到磁盘，以腾出物理内存，导致 swap 使用率持续上升。
- **OB-020** → **OB-019**: 随着 swap 使用率上升，系统可用物理内存进一步枯竭。当 GaussDB 进程或其子进程尝试申请更多内存，而系统已无物理内存且 swap 空间也接近耗尽时，Linux OOM Killer 被触发，选择高内存占用的进程（如 gaussdb）进行强制终止，以释放内存。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-019, OB-022
- 排除证据: 检查操作系统日志 /var/log/messages，发现 OOM Killer 杀死的进程是 gaussdb 的一个子进程（如 WAL writer、checkpointer），而非 CN 主进程本身。使用 gs_ctl status -D /path/to/data 检查 CN 进程状态，发现其仍在运行，只是服务不可用，这与进程直接 OOM 崩溃的表现不符。

### 假设 2: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 使用 df -h 命令检查 CN 节点数据目录、WAL 目录（pg_xlog/pg_wal）所在磁盘分区，发现磁盘使用率仅为 65%，远未达到阈值。同时，检查 pg_log 下的数据库日志，未发现 'could not write to WAL' 或 'No space left on device' 等与磁盘满直接相关的错误信息。排除了因磁盘空间不足导致 WAL 写入失败进而引发连锁反应的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统连续告警：1) CN-01 节点内存使用率超过95%，swap使用率快速上升。2) 随后告警显示 CN-01 节点有进程被 OOM Killer 终止。3) 业务侧反馈大量应用连接失败，查询超时。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA 登录 CN-01 节点，首先检查系统状态和数据库进程。

**观察到的现象**: OB-016, OB-022, OB-019

**执行的命令**:

```sql
top -c -u omm
```

```sql
free -h
```

```sql
dmesg | grep -i kill
```

```sql
gs_ctl status -D /gaussdb/data/dn1
```

**关键发现**: 1) top 显示多个 gaussdb 进程 CPU 使用率很高，物理内存几乎耗尽，swap 持续增长。2) dmesg 显示 oom-killer 杀死了 pid 为 xxxx 的进程，经查是 gaussdb 的一个后台进程。3) CN 主进程仍在运行。初步排除 CN 主进程直接崩溃（A4-RC-01）。检查磁盘空间，发现数据盘使用率正常（65%），排除磁盘满（A4-RC-02）。

**考虑的假设**: A4-RC-01, A4-RC-02
**排除的假设**: A4-RC-01 (CN进程仍在运行), A4-RC-02 (磁盘空间充足)

### 排查过程 [T+15m]

深入数据库内部，检查会话和线程状态。

**观察到的现象**: OB-018, OB-015, OB-014

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'CN-01';"
```

```sql
gsql -p 25308 -d postgres -c "SHOW max_connections; SHOW max_thread_num;"
```

**关键发现**: 1) pg_stat_activity 显示有超过 3000 个活跃（active）状态的会话，远超平时。2) thread_wait_status 显示活跃线程数已达 max_thread_num (1024)，且队列中有大量等待线程。3) 发现 max_connections 参数被错误地设置为 10000。结合业务反馈，确认在故障前有突发流量。

**考虑的假设**: B1-RC-10, A4-RC-04

### 根因确认 [T+30m]

综合分析，确认根因是配置错误与业务突发的共同作用。

**确认根因**: A4-RC-04, B1-RC-10
**证据**: 1) 参数证据：CN 节点的 max_connections 被误设为 10000，为突发海量连接提供了条件。2) 状态证据：pg_stat_activity 中活跃会话数激增至 3000+，thread_wait_status 显示线程池满载且队列积压。3) 时间关联：业务日志确认在故障时刻有营销活动上线，连接请求暴增。4) 因果链：错误的高连接数配置（A4-RC-04）和实际的突发高并发（B1-RC-10）共同导致大量活跃查询（OB-018）-> 线程耗尽与队列积压（OB-015, OB-014）-> 高CPU与高内存消耗（OB-016, OB-022）-> 内存耗尽触发 swap 和 OOM Killer（OB-020, OB-019）。

### 修复措施

采取紧急措施恢复服务，并修正配置。

**修复操作**:

- 1. 紧急联系业务方，暂停部分非核心流量。
- 2. 在业务低峰期，使用 gsql 连接 CN，执行 `ALTER SYSTEM SET max_connections = 2000;` 并重启 CN 节点使配置生效（将参数调整至与硬件资源匹配的合理值）。
- 3. 建议业务优化连接池配置，避免瞬时建立过多连接。
- 4. 审查所有 CN/DN 节点的关键参数配置，建立参数变更审核流程。
