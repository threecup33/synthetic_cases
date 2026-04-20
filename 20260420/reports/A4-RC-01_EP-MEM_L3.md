# 分布式GaussDB集群CN节点因内存泄漏触发OOM导致服务降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-01** → **OB-002**: CN进程因OOM崩溃后，其负责的协调节点功能失效，导致部分复杂查询（如涉及大表关联、排序的查询）在备CN或主DN上执行时，由于缺少有效的查询重写和计划优化，可能生成次优执行计划，引发大量磁盘排序或Hash溢出，产生临时文件。
- **OB-002** → **OB-022**: 大量磁盘排序和Hash溢出操作需要创建临时文件，这些操作会消耗大量进程私有内存（如排序工作区、Hash表溢出缓冲区），导致CN进程的‘other’内存（即非shared_buffers部分）使用率急剧升高。
- **OB-022** → **OB-020**: CN进程‘other’内存使用率持续升高，挤压操作系统可用内存。当物理内存不足时，操作系统开始将不活跃的内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-018**: 高swap使用率导致系统整体I/O负载增加，内存访问效率急剧下降。这使得正在执行的查询（特别是内存密集型查询）响应变慢，大量查询长时间停留在‘active’状态，无法完成，在pg_stat_activity中堆积。
- **OB-018** → **OB-019**: 大量‘active’查询持续占用内存资源（包括已分配和通过swap换出的），同时新的连接和查询仍在尝试分配内存。最终，系统物理内存和swap空间均被耗尽，触发Linux内核的OOM Killer，选择占用内存大的进程（如GaussDB的CN进程）强制终止以释放内存。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA通过gsql连接到尚存活的节点，执行 `SELECT * FROM pg_catalog.pg_stat_activity WHERE application_name = 'WAL Writer';` 未发现WAL Writer进程异常。检查CN节点的数据目录和WAL目录使用率：`df -h /gaussdb/data/db1/` 和 `du -sh /gaussdb/data/db1/pg_xlog/`，发现磁盘使用率为75%，WAL目录大小正常，未达到阈值。同时，查看CN日志（`/gaussdb/data/db1/pg_log/postgresql-*.log`）未发现‘could not write to log file’或‘disk full’相关错误。因此排除磁盘满导致WAL写入失败的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：集群中一个CN节点的操作系统内存使用率超过95%，swap使用率在10分钟内从5%飙升到40%，并伴随一条‘OOM Killer invoked’的系统日志告警。同时，业务侧反馈部分查询超时。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查集群状态，然后登录告警CN节点进行详细排查。初步怀疑是磁盘满导致WAL写入失败，进而引发连锁反应。

**观察到的现象**: OB-043, OB-018, OB-024, OB-025, OB-019

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT nodename, node_type, node_state FROM pgxc_node;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
df -h /gaussdb/data/db1/
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
grep -i 'oom\|kill' /var/log/messages | tail -5
```

```sql
ps aux | grep gaussdb | grep -v grep | head -5
```

**关键发现**: 集群状态显示为‘Degraded’，一个CN节点状态为‘Unknown’。在存活的CN上查询，发现大量查询处于‘active’状态。告警CN节点的数据目录磁盘使用率正常（75%），WAL目录大小正常。系统日志确认OOM Killer杀死了PID为‘5840’的进程，经查正是GaussDB的CN主进程。

**考虑的假设**: A4-RC-02
**排除的假设**: A4-RC-02：磁盘使用率未达阈值，WAL目录大小正常，且日志中无磁盘满相关错误。

### 根因确认 [T+25m]

排除磁盘问题后，聚焦内存使用。分析CN进程崩溃前的内存使用模式和系统指标，定位根本原因。

**执行的命令**:

```sql
分析 /gaussdb/data/db1/pg_log/postgresql-*.log 中CN进程崩溃前的日志
```

```sql
检查监控历史数据：CN节点的‘进程other内存’、‘临时文件生成速率’、‘活跃连接数’
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
分析coredump文件（如果生成）或通过/proc/<old_pid>/smaps的历史监控快照
```

**确认根因**: A4-RC-01
**证据**: 1. 数据库日志显示，在OOM前，该CN节点频繁记录‘temporary file: path "base/pgsql_tmp/...", size ...’的警告，表明大量临时文件生成（OB-002）。2. 监控历史图表显示，在崩溃前1小时，该CN节点的‘进程other内存’指标（OB-022）从稳定值开始呈线性增长，与临时文件生成速率正相关，最终接近‘max_process_memory’配置上限。3. 结合业务反馈，当时正运行一批涉及大表排序和Hash连接的分析报表，这些查询因缺乏优化（可能因统计信息问题）而大量使用磁盘临时文件。CN进程在处理这些查询时，用于管理查询执行上下文、排序工作区等动态内存持续泄漏性增长，未能及时释放，最终耗尽内存触发OOM。

### 修复措施

短期恢复服务并防止同类问题发生。

**修复操作**:

- 使用 cm_ctl start -n <node_name> 重启故障CN节点，使其重新加入集群。
- 优化引发大量临时文件的SQL语句，检查并更新相关表的统计信息：`ANALYZE <table_name>;`。
- 临时调高该CN节点的‘max_process_memory’参数（需评估整体物理内存），为内存增长提供缓冲。
- 设置更激进的‘idle_in_transaction_session_timeout’和‘statement_timeout’，防止查询和事务长时间占用资源。
- 长期计划：升级数据库版本至包含相关内存泄漏修复的补丁，并对应用进行负载测试，识别并优化内存消耗模式异常的查询。
