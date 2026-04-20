# 高并发下 shared_buffers 配置不当与连接数激增共同导致查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `64GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-01** → **OB-023**: shared_buffers静态配置为物理内存的80%，导致数据库启动后即占用大量共享内存，接近操作系统分配给数据库的内存上限。
- **OB-023** → **OB-020**: 数据库进程（包括后台进程和会话进程）可用的操作系统页面缓存（page cache）被严重挤占。当需要读取不在shared_buffers中的数据页时，操作系统因缺乏可用内存缓存，频繁触发缺页中断，并开始将不活跃的内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 频繁的swap in/out操作以及因缺少page cache而必须进行的磁盘物理读，导致磁盘I/O队列深度增加，平均等待时间（await）显著升高。
- **OB-028** → **OB-031**: 磁盘I/O等待时间高直接转化为存储子系统对数据库进程的响应延迟增加，表现为存储读写延迟突增。
- **B1-RC-10** → **OB-001**: 应用连接池配置过大，导致大量并发查询涌入。在高并发压力下，即使原本可以使用索引的查询，也可能因为优化器成本估算或资源争抢，退化为全表扫描以快速获取执行计划。
- **B1-RC-10** → **OB-002**: 高并发查询导致大量排序和哈希操作同时进行。由于每个会话的work_mem是独立的，大量并发操作会瞬间消耗大量内存，超出物理内存限制，触发磁盘临时文件（temp files）的生成。
- **OB-001** → **OB-031**: 全表扫描需要从磁盘读取大量数据块。在OS page cache不足的情况下，这些读操作几乎都是物理读，进一步加剧了存储I/O压力，与swap I/O叠加，导致读写延迟更加恶化。
- **OB-002** → **OB-031**: 磁盘排序和哈希溢出需要读写临时文件，产生额外的磁盘I/O，与已有的高I/O负载叠加，共同推高存储读写延迟。
- **OB-031** → **OB-004**: 所有需要磁盘I/O的查询操作（包括数据页读取、临时文件读写、WAL写入等）都因存储延迟高而变慢，最终导致用户感知的查询响应时间异常升高。

## 误导假设

### 假设 1: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-002, OB-020
- 排除证据: 通过 gsql 连接数据库，查询 `SELECT name, setting FROM pg_settings WHERE name LIKE '%work_mem%';` 发现 work_mem 配置为 64MB，属于合理范围。同时查询 `dbe_perf.session_memory` 视图，统计当前所有会话的 work_mem 使用峰值，总和远小于物理内存，排除了因单个 work_mem 设置过大导致内存耗尽的可能性。OB-002 和 OB-020 现象主要由高并发和 OS cache 不足引起。

### 假设 2: C2-RC-03 — 长连接内存泄漏未释放

- 支持该假设的 OB: OB-020, OB-023
- 排除证据: 使用 `top` 命令观察各 `gaussdb` 进程的 RES 内存使用，并持续监控一段时间（如10分钟）。未发现单个进程内存持续线性增长。通过 `gsql` 执行 `SELECT datname, pid, usename, application_name, state, backend_start FROM pg_stat_activity WHERE state = 'idle';` 检查空闲长连接，数量正常。重启几个疑似空闲连接后，系统整体内存压力（swap使用率）并未立即缓解，表明内存压力非由少数连接泄漏导致，而是全局性配置问题。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用团队告警，多个核心业务接口响应时间从平均 200ms 飙升至 5-10 秒，部分查询超时。监控大屏显示数据库主节点查询平均响应时间曲线异常陡升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先登录数据库主节点，检查当前活动会话和资源情况。

**观察到的现象**: OB-018, OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
free -h
```

```sql
iostat -x 1 5
```

**关键发现**: 发现活跃会话数超过 300，大量会话状态为 'active'，且 wait_event 多为 'DataFileRead'。top 显示 CPU 使用率约 70%，但 iowait 很高。free 显示可用内存极少，swap 使用量达 20GB 且仍在增长。iostat 显示磁盘 await 持续在 100ms 以上，util 接近 100%。

**考虑的假设**: C2-RC-02, C2-RC-03, C1-RC-01
**排除的假设**: C1-RC-01 (通过检查 pg_stat_statements 未发现单一全表扫描语句异常增多，而是大量不同查询变慢)

### 排查过程 [T+20m]

DBA 深入分析内存使用和 SQL 执行模式。检查数据库内存配置和会话级内存使用，并分析慢查询执行计划。

**观察到的现象**: OB-001, OB-002, OB-023

**执行的命令**:

```sql
gsql -d postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name IN ('shared_buffers', 'work_mem', 'max_connections');"
```

```sql
gsql -d postgres -c "SELECT sum(work_mem_used) as total_work_mem_used FROM dbe_perf.session_memory;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.memory_node_detail WHERE memorytype = 'ProcessMemory' AND nodename = 'dn_6001' ORDER BY totalsize DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE create_date > '2024-01-01';"
```

```sql
find /opt/gaussdb/data/dn_6001/base/ -name "pgsql_tmp*" | wc -l
```

```sql
gsql -d postgres -c "SELECT temp_files, temp_bytes FROM pg_stat_database WHERE datname = current_database();"
```

**关键发现**: 1. shared_buffers 配置为 64GB，而服务器物理内存为 80GB。2. 当前 work_mem 总使用量约 8GB。3. 内存明细显示 `SCTPCOMM` 和 `STORAGE` 占用最大。4. 示例查询的执行计划显示为 Seq Scan，且 Buffers 显示 shared hit 率很低，大量 read。5. 临时文件数量众多，temp_bytes 增长迅速。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-01 (该表上存在索引，但在高并发和I/O压力下，优化器可能选择全表扫描，这是结果而非根本原因)

### 根因确认 [T+40m]

将各项观察串联，构建因果链。关键证据表明内存配置和并发负载是根本原因。

**确认根因**: C2-RC-01, B1-RC-10
**证据**: 1. **C2-RC-01证据**：`shared_buffers` (64GB) 占物理内存(80GB)比例高达80%，严重挤占OS page cache。通过 `cat /proc/meminfo` 观察 `Cached` 值极低，而 `SwapCached` 很高，证实了OS缓存缺失和swap活跃。这是导致所有磁盘读操作（包括正常数据读和swap）延迟高的根源。2. **B1-RC-10证据**：`pg_stat_activity` 显示活跃会话数持续在300+，接近 `max_connections` 的1/3，且应用确认在告警前提升了并发线程数。高并发导致：(a) 优化器更倾向于使用全表扫描（OB-001）以避免索引随机读争抢；(b) 大量并发排序/哈希操作耗尽可用内存，触发磁盘临时文件（OB-002）。这两个因素产生的额外I/O与已存在的存储高延迟（OB-031）形成正反馈，最终导致查询响应时间雪崩（OB-004）。

### 修复措施

采取临时缓解和长期优化措施。

**修复操作**:

- **临时措施**：1. 与业务方协调，暂时降低应用并发度。2. 在业务低峰期，动态调整 `shared_buffers` 参数：`gsql -d postgres -c 'ALTER SYSTEM SET shared_buffers TO \"48GB\";'` 并执行 `gs_ctl reload` 使配置生效（需重启才能完全释放内存，但新值会为后续重启做准备）。3. 清理部分临时文件释放磁盘空间。
- **长期措施**：1. 规划在维护窗口重启数据库，使新的 `shared_buffers` (48GB) 生效，为OS保留约40%内存。2. 优化应用，引入查询队列或连接池限流，控制数据库并发连接数。3. 对频繁进行排序/哈希查询的业务SQL进行优化，考虑增加索引或调整业务逻辑。4. 对 `large_table` 等大表进行定期 analyze 并考虑分区。
