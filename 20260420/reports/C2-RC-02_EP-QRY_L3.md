# 高并发报表查询因work_mem配置不当引发内存压力与I/O瓶颈，导致响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `1GB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-02** → **OB-022**: work_mem参数设置过高（如1GB），当大量并发查询（如报表生成）同时执行排序或Hash操作时，每个会话会申请独立的work_mem内存，导致数据库进程的‘other’内存（非shared_buffers部分）使用率急剧攀升。
- **OB-022** → **OB-020**: 数据库进程‘other’内存使用率过高，挤占了操作系统可用内存，迫使操作系统将部分不活跃的内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 频繁的内存页交换（swap in/out）产生了大量的磁盘I/O操作，与数据库正常的读写I/O形成竞争，导致磁盘I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-002**: 高磁盘I/O等待导致数据库进程执行磁盘排序或Hash溢出（写入temp files）时，I/O操作变得极其缓慢，temp files的生成和读写时间显著增加。
- **OB-002** → **OB-004**: 由于磁盘排序/Hash溢出操作严重依赖缓慢的磁盘I/O，原本可以在内存中快速完成的查询操作，响应时间因此异常升高，导致应用超时和用户投诉。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，使用 `SHOW shared_buffers;` 命令检查，发现 shared_buffers 配置为 16GB，而服务器总内存为 128GB，该配置在合理范围内（通常建议为总内存的1/4）。同时，使用 `gsql -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%shared_buffers%';"` 确认配置未在运行时被修改。操作系统 `free -h` 命令显示，在内存压力出现时，shared_buffers 占用的内存是稳定的，而 buffer cache 和 free memory 的下降与数据库进程‘other’内存的上升趋势完全吻合，排除了 shared_buffers 配置过高导致内存争抢的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，称多个定时报表任务执行超时，用户无法访问报表页面。通过监控系统查看，发现主库（Primary）的数据库平均查询响应时间（P99）从平时的200ms飙升至15秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录问题主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-016, OB-017, OB-028, OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usesysid, usename, application_name, client_addr, backend_start, xact_start, query_start, state_change, waiting, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/stat | cut -d' ' -f4`
```

```sql
iostat -x 1 5
```

```sql
free -h
```

**关键发现**: 1. `pg_stat_activity` 显示有超过50个活跃会话正在执行复杂的报表查询，涉及多表JOIN和ORDER BY操作。2. `top` 命令显示 gaussdb 进程的 RES 内存占用高达 90GB，VIRT 超过 120GB。3. `iostat` 显示数据盘（`/dev/vdb`）的 `%util` 持续100%，`await` 高达500ms以上。4. `free -h` 显示可用内存（`available`）仅剩几百MB，swap使用量（`swap used`）达到20GB且仍在增长。

**考虑的假设**: C2-RC-01, C2-RC-02, C4-RC-01
**排除的假设**: C4-RC-01 — 随机读负载突增：虽然I/O等待高，但`iostat`显示`r/s`（读IOPS）并未异常突增，且`svctm`（服务时间）正常，说明不是存储本身随机读压力导致，而是有其他原因引发了I/O排队。

### 根因确认 [T+30m]

DBA深入分析内存使用构成和具体查询行为，以定位内存压力的源头。

**确认根因**: C2-RC-02
**证据**: 1. 使用 `gsql -c "SELECT name, setting FROM pg_settings WHERE name='work_mem';"` 发现 `work_mem` 被设置为 `1GB`。2. 结合 `pg_stat_activity` 中大量活跃的排序/聚合查询，使用 `gsql -c "SELECT pid, query, now()-query_start as duration FROM dbe_perf.session_stat WHERE state='active' AND query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%';"` 确认了这些查询正是内存消耗大户。3. 通过操作系统工具 `pmap -x <gaussdb_pid>` 分析进程内存映射，发现大量匿名内存段（anon）占用极高，这与每个会话独立申请大块 `work_mem` 的行为相符。4. 计算并发会话数（约50）与 `work_mem`（1GB）的乘积，理论峰值内存需求可达50GB，远超系统为数据库‘other’内存预留的空间，这直接导致了内存耗尽、触发swap和后续的I/O瓶颈。

### 修复措施

临时降低work_mem参数，并优化查询与长期规划。

**修复操作**:

- 1. 紧急与业务方沟通，暂时停止非关键报表任务，降低并发压力。
- 2. 使用 gsql 连接数据库，动态调整 work_mem 参数：`gsql -c \"ALTER SYSTEM SET work_mem TO '64MB';\"` 并执行 `gsql -c \"SELECT pg_reload_conf();\"` 使配置生效。
- 3. 观察监控，确认 swap 使用率停止增长并开始下降，磁盘 I/O 等待（await）逐渐恢复正常，查询响应时间回落。
- 4. 后续优化：a) 对高频报表查询创建合适的索引，减少排序和Hash操作的数据量。b) 根据业务负载特征，将 work_mem 设置为一个更合理的值（如 32MB-128MB），并考虑使用资源组（Resource Group）对不同业务线进行内存隔离。c) 建立慢查询定期评审机制。
