# work_mem参数配置过大导致并发查询触发OOM Killer

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `work_mem` = `1GB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-02** → **OB-020**: 数据库参数work_mem被设置为1GB，当多个并发查询（如排序、哈希连接）同时执行时，每个查询都会尝试分配高达1GB的工作内存。这些并发内存分配请求迅速耗尽节点的物理内存，迫使操作系统将大量内存页交换（swap）到磁盘以腾出空间，导致swap使用率持续快速上升。
- **OB-020** → **OB-019**: 持续高涨的swap使用率导致系统内存严重不足，可用内存（free memory）急剧下降。当系统物理内存和swap空间均接近耗尽时，Linux内核的OOM Killer被触发，开始选择并终止占用大量内存的进程（包括GaussDB的backend进程），以阻止系统完全僵死。

## 诊断过程

### 告警触发 [T+0m]

凌晨业务高峰时段，监控系统连续告警：1）数据库主节点内存使用率超过95%；2）操作系统swap使用率在5分钟内从10%飙升至80%；3）紧接着，告警显示数据库主节点有进程被OOM Killer终止，部分客户端连接中断，报错“connection reset by peer”。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA通过SSH登录主节点，首先检查系统内存状态，确认OOM事件。随后连接数据库，检查当前活跃会话和资源消耗。

**观察到的现象**: OB-020, OB-019

**执行的命令**:

```sql
# 检查系统内存和OOM日志
```

```sql
free -h
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
# 连接数据库检查活跃会话
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pid, query_id, statement, min_mem, max_mem, est_mem FROM dbe_perf.statement_memory;"
```

```sql
# 检查数据库关键内存参数
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

```sql
gsql -d postgres -c "SHOW shared_buffers;"
```

**关键发现**: 1. 系统命令`free`显示swap使用率高达85%且仍在缓慢增长。2. 系统日志确认`gaussdb`进程因OOM被kill。3. `pg_stat_activity`显示有超过30个活跃会话正在执行包含`ORDER BY`和`GROUP BY`的复杂报表查询。4. `dbe_perf.statement_memory`视图显示多个查询的`est_mem`（预估内存）接近1GB。5. 数据库参数`work_mem`被设置为1GB。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-05
**排除的假设**: C2-RC-01 (shared_buffers配置过高挤占OS cache): 参数`shared_buffers`为16GB，而服务器总内存为64GB，占比25%，属于合理范围，且该参数是静态分配，不会因并发查询数波动。排除。, C2-RC-05 (大量并发hash join同时持有内存): 现场确实存在并发查询，但`statement_memory`显示高内存消耗的查询主要是排序操作，且根本诱因是`work_mem`参数过大，而非特定的hash join操作。此RC是C2-RC-02的一个具体表现，非独立根因。

### 根因确认 [T+15m]

结合参数配置和现场查询特征，确认根因。通过模拟计算验证内存消耗总量。

**确认根因**: C2-RC-02
**证据**: 计算潜在内存消耗峰值：`work_mem` (1GB) * 并发复杂查询数 (30+) > 30GB。这远超了扣除`shared_buffers` (16GB) 和系统开销后的可用物理内存（约40GB）。当这些查询并发执行时，其工作内存需求总和瞬间压垮物理内存，是导致swap激增并最终触发OOM的直接原因。参数`work_mem=1GB`是为处理极个别大查询而设，未考虑到高并发场景下的叠加效应，配置严重不合理。

### 修复措施

紧急调整`work_mem`参数，并优化查询。

**修复操作**:

- 1. 在业务低峰期，使用gsql动态调整主库work_mem参数：`ALTER SYSTEM SET work_mem TO '64MB';`。随后执行`SELECT pg_reload_conf();`使参数生效。
- 2. 观察内存和swap使用率，确认逐渐回落至正常水平。
- 3. 将参数变更写入postgresql.conf配置文件，确保重启后生效。
- 4. 建议应用侧对报表查询进行错峰调度，并审查是否所有查询都需要如此大的排序内存，考虑为特定会话在查询级设置`SET work_mem`。
