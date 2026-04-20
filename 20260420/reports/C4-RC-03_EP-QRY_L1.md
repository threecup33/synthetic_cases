# shared_buffers配置过小导致查询响应时间异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-03** → **OB-028**: shared_buffers配置过小，导致数据库无法在内存中缓存足够的热数据页。大量查询请求无法命中缓存，必须从磁盘读取数据，引发持续且高频率的物理I/O操作，使得磁盘I/O等待队列变长，await指标持续处于高位。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续升高，意味着每个I/O请求的响应时间变长。由于查询执行严重依赖从磁盘读取数据，I/O延迟直接叠加到查询的总响应时间上，导致原本毫秒级的查询响应时间异常升高至秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心交易查询响应时间从平均50ms突增至5s以上，部分查询超时，用户投诉系统卡顿。通过gsql连接到主库，执行`SELECT * FROM dbe_perf.session_stat WHERE query like '%关键交易%';`，观察到多个会话的state为‘active’，且query_duration异常高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是锁等待或慢查询导致。检查锁信息和慢SQL。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT query, query_start, state, query_duration FROM dbe_perf.session_stat WHERE query_duration > '5s' ORDER BY query_duration DESC LIMIT 10;"
```

**关键发现**: 未发现未授予的锁（granted均为true），排除了锁竞争。慢SQL列表显示，响应时间高的查询涉及多个不同的表，且执行计划本身并无异常（如全表扫描），但执行时间波动巨大。

**考虑的假设**: B2-RC-01, B1-RC-01
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：未发现阻塞锁。, B1-RC-01（缺少必要索引）：检查相关表索引均存在，且执行计划显示使用了索引扫描。

### 排查过程 [T+25m]

转向检查系统资源。使用操作系统工具和数据库I/O视图，发现磁盘I/O异常。

**观察到的现象**: OB-028

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT datname, blks_read, blks_hit, (blks_hit::float / NULLIF(blks_hit+blks_read, 0)) as hit_ratio FROM pg_stat_database WHERE datname NOT IN ('template0', 'template1', 'postgres');"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, heap_blks_read, heap_blks_hit, idx_blks_read, idx_blks_hit FROM dbe_perf.statio_all_tables ORDER BY (heap_blks_read + idx_blks_read) DESC LIMIT 10;"
```

**关键发现**: 1. iostat显示磁盘设备`await`指标持续在100ms以上，远高于正常值（<10ms）。2. 数据库整体缓存命中率（hit_ratio）仅为65%，远低于健康阈值（>99%）。3. 业务核心表的heap_blks_read和idx_blks_read值非常高，说明大量数据块是从磁盘读取的。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-01（随机读负载突增）：业务负载监控显示QPS平稳，未出现突增。, C4-RC-02（checkpoint期间full_page_writes致I/O突发）：检查`pg_stat_bgwriter`，checkpoints_timed和checkpoints_req频率正常，且高I/O等待是持续性的，非周期性突发。

### 根因确认 [T+40m]

结合低缓存命中率和高磁盘I/O等待，怀疑是数据库缓冲区配置问题。检查shared_buffers配置。

**确认根因**: C4-RC-03
**证据**: 执行`gsql -d postgres -c 'SHOW shared_buffers;'`，结果显示`shared_buffers`仅为128MB。而该实例物理内存为32GB，通常建议shared_buffers配置为物理内存的25%-40%。过小的shared_buffers（128MB）完全无法容纳业务的热数据集，导致几乎所有查询都需要访问磁盘，引发持续的、高延迟的物理I/O（OB-028），最终表现为查询响应时间异常升高（OB-004）。

### 修复措施

动态调整shared_buffers参数并重启数据库实例生效。

**修复操作**:

- 1. 使用gsql连接到数据库，修改postgresql.conf文件中的shared_buffers参数：`sed -i "s/^shared_buffers = .*/shared_buffers = 8GB/" /gaussdb/data/db1/postgresql.conf`。
- 2. 在操作系统层面，确保内核参数`kernel.shmmax`和`kernel.shmall`支持更大的共享内存。
- 3. 通过主备切换或维护窗口，使用`gs_ctl restart -D /gaussdb/data/db1`重启主库实例。
- 4. 重启后，监控显示磁盘await降至5ms以下，数据库缓存命中率提升至99.5%，业务查询响应时间恢复正常。
