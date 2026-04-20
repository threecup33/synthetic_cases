# 共享内存配置过高与全表扫描并发叠加触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `56GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-01** → **OB-023**: shared_buffers静态配置为物理内存的70%，导致数据库启动后即占用大量内存，共享内存段使用率始终处于高位。
- **C1-RC-01** → **OB-001**: 业务高峰期并发执行大量报表查询，这些查询由于缺少索引或统计信息滞后，优化器选择了全表扫描的执行计划。
- **OB-001** → **OB-028**: 大量并发全表扫描产生密集的随机I/O，远超磁盘IOPS能力，导致磁盘I/O队列堆积，await指标持续升高。
- **OB-023** → **OB-020**: shared_buffers占用过多内存，导致操作系统可用于文件缓存（page cache）的内存严重不足。当业务查询需要读取数据页时，系统频繁触发内存回收，将不活跃的进程内存交换（swap）到磁盘。
- **OB-020** → **OB-028**: swap活动本身产生额外的磁盘I/O，与业务I/O形成竞争，进一步加剧了磁盘I/O等待时间。
- **OB-028** → **OB-004**: 磁盘I/O成为瓶颈，所有依赖磁盘读写的查询响应时间均显著增加，包括原本较快的查询。
- **OB-004** → **OB-005**: 查询响应时间恶化到一定程度，从用户角度看，大量查询长时间处于‘running’状态，无法返回结果。
- **OB-005** → **OB-019**: 大量查询长时间运行不释放，其进程占用的内存（包括work_mem等）无法回收。在OS cache已被挤占、swap持续活动的基础上，系统可用内存耗尽，最终触发OOM Killer强制终止进程以释放内存。

## 误导假设

### 假设 1: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-019, OB-005
- 排除证据: 通过 gsql 连接数据库，查询 `SELECT pid, query, state, usename, (pg_stat_get_activity(pid)).query_mem / 1024 / 1024 AS query_mem_mb FROM pg_stat_activity WHERE state != 'idle' AND query NOT LIKE '%pg_stat_activity%';` 发现，虽然存在大量运行中查询，但每个查询的实时内存使用（query_mem）远低于 work_mem 配置值（64MB）。同时，检查 `dbe_perf.session_memory` 视图，未发现单个会话占用数百MB work_mem 的情况，排除了并发查询因work_mem过大而瞬间耗尽内存的可能。

### 假设 2: C2-RC-03 — 长连接内存泄漏未释放

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 检查长时间存在的连接：`SELECT count(*) FROM pg_stat_activity WHERE state = 'idle' AND now() - state_change > interval '1 hour';` 数量很少。进一步使用 `gs_ssh -c "ps aux | grep gaussdb | grep -v grep"` 在操作系统层面观察 GaussDB 主进程及其子进程的 RSS 内存，在业务低谷期（如凌晨）内存并未显著下降，说明不是连接累积的内存泄漏。内存高占用是持续性的，与连接创建销毁无关。同时，通过 `gs_ssh -c "cat /proc/$(pgrep -x gaussdb)/status | grep VmPeak"` 查看进程峰值内存，与当前内存接近，无异常增长曲线。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1. 主机可用内存低于5%阈值告警；2. Swap使用率超过80%告警；3. 数据库主节点进程异常重启告警。登录服务器查看/var/log/messages，发现存在 `"Out of memory: Killed process ... (gaussdb)"` 记录，确认 OOM Killer 被触发，杀死了数据库进程，导致服务短暂中断后由集群管理软件重启。

**观察到的现象**: OB-019

### 排查过程 [T+10m]

DBA登录故障主节点，首先检查系统资源现状和历史趋势。

**观察到的现象**: OB-020, OB-028, OB-023, OB-018

**执行的命令**:

```sql
gs_ssh -c "free -h"
```

```sql
gs_ssh -c "iostat -x 1 5"
```

```sql
gs_ssh -c "sar -B 1 5"
```

```sql
gsql -d postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name IN ('shared_buffers', 'work_mem', 'max_connections');"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.shared_memory_detail;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

**关键发现**: 1. 系统总内存80G，free内存仅剩几百MB，swap used 30G且si/so持续不为零。2. iostat显示磁盘util持续100%，await高达数百ms。3. shared_buffers配置为56GB。4. 共享内存详情显示shared_buffers占用绝大部分共享内存。5. 数据库中有超过200个active状态的连接。

**考虑的假设**: C2-RC-02, C2-RC-03, C1-RC-01
**排除的假设**: C2-RC-02 (通过检查实时query_mem排除), C2-RC-03 (通过检查长连接和进程内存趋势排除)

### 根因确认 [T+45m]

排除work_mem和内存泄漏后，聚焦于shared_buffers配置和业务负载分析。检查慢查询日志和当前执行计划。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, query, now() - query_start AS duration FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) <某条长时间运行的查询>;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM pg_stat_user_tables ORDER BY seq_tup_read DESC LIMIT 5;"
```

**确认根因**: C2-RC-01, C1-RC-01
**证据**: 1. 多条运行时间最长的查询执行计划显示为全表扫描（Seq Scan）。2. pg_stat_user_tables中显示几个核心报表表的seq_tup_read在短时间内激增数亿。3. 结合配置分析：shared_buffers=56GB，在80GB总内存的机器上，仅留给操作系统约24GB（需包含内核、其他进程、page cache）。当突发大量全表扫描时，需要将数据从磁盘读入page cache，但page cache空间严重不足，触发内存回收和swap。swap活动与业务IO竞争，导致IO延迟暴增，查询更慢，堆积更多进程，每个进程都占用一定内存，最终系统总内存耗尽触发OOM。根本原因是静态内存分配（shared_buffers）过高与动态高IO负载（全表扫描）的叠加效应。

### 修复措施

采取短期缓解和长期优化结合的措施。

**修复操作**:

- 短期：通过 gs_guc reload 动态将 shared_buffers 调整为 32GB (`gs_guc reload -D /gaussdb/data/db1 -c "shared_buffers=32GB"`)，立即释放内存给OS。
- 优化：为识别出的频繁全表扫描查询创建合适索引。
- 调度：将耗时报表查询调整至业务低峰期执行。
- 监控：增强对序列扫描和swap使用率的监控告警。
