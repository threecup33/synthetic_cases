# 存储硬件性能退化引发高I/O等待，导致CPU使用率异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）性能退化，导致其内部处理I/O请求的延迟（如读写响应时间）显著增加，表现为数据库层面感知到的存储读写延迟突增。
- **OB-031** → **OB-028**: 存储读写延迟的突增，直接导致操作系统层面统计的磁盘I/O等待时间（await）持续处于高位，因为每个I/O请求都需要等待更长时间才能完成。
- **OB-028** → **OB-016**: 高磁盘I/O等待率导致大量数据库进程（如后端连接、后台进程）在等待I/O时处于不可中断睡眠（D）状态。操作系统调度器会频繁切换上下文，试图让其他进程运行，但大部分进程都在等待I/O，导致CPU大量时间消耗在系统态（sys）的调度和I/O等待处理上，整体CPU使用率（特别是系统态）持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，且系统态（sys）CPU占用率异常偏高，接近70%。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先怀疑是业务SQL导致CPU高负载。使用gsql连接数据库，查询dbe_perf.session_stat视图，发现大量活跃会话状态为‘active’，但CPU时间消耗并不极端。同时，使用top命令观察，发现大量进程状态为‘D’（不可中断睡眠）。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, cpu_time FROM dbe_perf.session_stat WHERE state != 'idle' ORDER BY cpu_time DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 活跃查询数量正常，但top显示大量‘D’状态进程和极高的wa（I/O等待）百分比（超过60%）。这提示I/O可能是瓶颈。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01（大量并发全表扫描）、C1-RC-02（高并发短查询CPU争抢）被排除，因为活跃查询的CPU时间不高，且进程状态显示主要阻塞在I/O等待。

### 根因确认 [T+15m]

DBA将排查重点转向I/O子系统。首先使用iostat命令查看磁盘详细指标，发现数据库数据盘（/dev/sdb）的await指标持续高达数百毫秒，而util（利用率）并未达到100%。这指向磁盘本身响应慢，而非单纯的队列满。接着，检查数据库内部I/O统计，发现近期平均单次I/O响应时间显著增长。最后，联系基础设施团队，获取该磁盘（SSD）的SMART健康状态报告，发现多项关键指标（如Media_Wearout_Indicator、Reallocated_Sector_Ct）已接近或超过阈值，确认存储硬件性能严重退化。

**执行的命令**:

```sql
iostat -x 1 10 /dev/sdb
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement_iostat_complex_runtime;"
```

```sql
# 与基础设施团队协作获取SMART日志：smartctl -a /dev/sdb
```

**确认根因**: C4-RC-05
**证据**: 1. iostat显示await持续高达300ms+，但util仅为70%-80%，非饱和状态。2. 数据库内部I/O监控显示平均读延迟从平时的<5ms增长到>100ms。3. SMART日志显示SSD的Media_Wearout_Indicator为5%（已严重磨损），Reallocated_Sector_Ct（重映射扇区数）超过预警值。

### 修复措施

硬件性能退化无法通过软件配置修复，需更换存储介质。

**修复操作**:

- 1. 启动应急预案，通过cm_ctl手动切换至备节点，将业务流量导向备库。
- 2. 在维护窗口期，协调硬件团队更换故障SSD。
- 3. 使用gs_basebackup从当前主节点（原备节点）重建故障节点的数据目录。
- 4. 恢复主备复制关系，并将业务切回原主节点（新硬盘）。
- 5. 建议建立定期的存储硬件健康度巡检机制，纳入SMART监控。
