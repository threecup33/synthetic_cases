# 主库CPU持续高负载，根源竟是shared_buffers配置过高挤占OS cache

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `shared_buffers` = `64GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-01** → **OB-028**: shared_buffers配置过高（如64GB），导致操作系统文件缓存（OS cache）可用内存严重不足。当数据库需要读取不在shared_buffers中的数据页时，无法从OS cache命中，必须从磁盘进行物理I/O读取，造成磁盘I/O等待率（await）持续处于高位。
- **OB-028** → **OB-016**: 高磁盘I/O等待导致数据库进程频繁阻塞在I/O系统调用上。当大量查询因等待磁盘I/O而处于D状态（不可中断睡眠）时，CPU空闲时间减少。同时，操作系统调度器会频繁唤醒等待I/O完成的进程，上下文切换开销剧增，最终表现为CPU使用率（主要是sys系统态）持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，且load average（15分钟）达到32，远超CPU核数（16核）。业务反馈部分查询响应时间变慢。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录主库节点，首先使用top命令确认CPU使用情况，发现sys系统态CPU占用高达60%，user态约35%，iowait约5%。初步怀疑是大量并发查询或锁等待导致。

**观察到的现象**: OB-018

**执行的命令**:

```sql
top -c
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: top显示大量进程处于D状态（不可中断睡眠）。gsql查询显示有约200个活跃（active）查询，但未发现大量锁等待。

**考虑的假设**: C1-RC-01, C1-RC-02, B3-RC-01
**排除的假设**: C1-RC-01：未发现大量全表扫描的执行计划。, C1-RC-02：查询并发数并未显著超过历史峰值。, B3-RC-01：查询pg_locks和pg_stat_activity未发现严重的锁等待链。

### 排查过程 [T+15m]

怀疑是I/O瓶颈导致进程阻塞，进而推高CPU使用率。使用iostat命令检查磁盘I/O状况。同时，检查数据库内存配置，并与系统总内存进行对比。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name IN ('shared_buffers', 'work_mem');"
```

```sql
free -g
```

**关键发现**: iostat显示数据盘（/dev/sdb）的await指标持续在100ms以上，util接近100%，表明磁盘I/O等待非常严重。数据库配置显示shared_buffers为64GB。系统总内存为128GB，free命令显示可用内存（free+buff/cache）仅剩约10GB。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03, C2-RC-01
**排除的假设**: C4-RC-01：业务负载模式未发生突变。, C4-RC-02：checkpoint相关指标（pg_stat_bgwriter）未发现异常。, C4-RC-03：shared_buffers配置为64GB，对于128GB总内存来说并不算小。

### 根因确认 [T+25m]

深入分析内存使用。shared_buffers配置为64GB，但数据库进程本身（如backend processes）还会消耗额外内存。操作系统内核和文件缓存（OS cache）被严重挤占。当查询需要读取的数据页不在shared_buffers中时，由于OS cache不足，无法缓冲磁盘读取，导致每次cache miss都引发直接的物理I/O，这是高await和后续高CPU sys使用率的根本原因。

**确认根因**: C2-RC-01
**证据**: 1. 系统总内存128GB，shared_buffers独占64GB，加上其他进程开销，留给OS cache的内存严重不足（仅约10GB）。2. 通过`cat /proc/meminfo`查看`Cached`字段值远低于历史正常水平。3. 数据库缓存命中率查询（`SELECT sum(blks_hit)*100/sum(blks_hit+blks_read) AS hit_ratio FROM dbe_perf.statement;`）显示近期有下降趋势，但未到极低值，说明问题主要在于从shared_buffers到磁盘之间的OS cache层失效，导致I/O路径变长且无缓冲。

### 修复措施

动态调整shared_buffers参数，释放内存给操作系统文件缓存。

**修复操作**:

- 1. 使用gsql连接数据库，执行 `ALTER SYSTEM SET shared_buffers TO '32GB';`。
- 2. 执行 `SELECT pg_reload_conf();` 使配置生效（openGauss 5.0.0支持动态修改shared_buffers）。
- 3. 观察系统监控，确认磁盘await指标下降，CPU sys使用率回落，可用内存（含cache）回升。
- 4. 后续规划在业务低峰期重启数据库实例，使新的shared_buffers配置完全生效，并持续监控性能。
