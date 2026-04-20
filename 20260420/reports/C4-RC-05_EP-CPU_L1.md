# 存储硬件性能退化引发主库CPU使用率持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-05** → **OB-028**: 存储硬件（如SSD/NVMe）性能退化，导致物理读写延迟（await）显著增加，I/O子系统成为瓶颈。
- **OB-028** → **OB-016**: 数据库进程（如backend、bgwriter）因I/O等待（iowait）时间变长，在等待磁盘响应期间，CPU被计入iowait状态，导致操作系统层面观测到的整体CPU使用率（user+sys+iowait）持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主库（Primary）节点CPU使用率持续超过95%，持续时间超过15分钟。告警来源为操作系统监控。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主库节点，首先怀疑是数据库内部高并发查询或后台进程导致CPU饱和。

**观察到的现象**: OB-016, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active';"
```

```sql
top -c -u omm
```

**关键发现**: 1. `pg_stat_activity`显示活跃会话数量正常，且大部分查询状态为`active`，但`wait_event_type`多为`IO`。2. `top`命令显示，CPU使用率中`%wa`（iowait）占比高达65%，`%us`和`%sy`合计约30%。这表明CPU时间大量消耗在等待I/O上。

**考虑的假设**: C1-RC-01, C1-RC-02, C4-RC-01, C4-RC-05
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查活跃查询，未发现异常的全表扫描模式。, C1-RC-02 (高并发短查询CPU争抢)：并发连接数正常，且CPU的user模式使用率不高。, C4-RC-01 (随机读负载突增)：业务负载监控显示查询QPS平稳，未出现突增。

### 根因确认 [T+25m]

排除数据库内部原因后，聚焦于存储I/O性能。使用操作系统工具深入分析磁盘I/O状态。

**确认根因**: C4-RC-05
**证据**: 1. 执行 `iostat -x 1 10` 命令，观察到数据盘（`/dev/nvme0n1`）的`await`（平均I/O等待时间）持续在100ms以上（正常应<10ms），`%util`接近100%。2. 对比历史监控基线，该磁盘的`r_await`和`w_await`在过去一周内呈缓慢上升趋势，而IOPS和吞吐量并未显著增加。3. 检查存储硬件SMART信息（`smartctl -a /dev/nvme0n1`），发现`Media and Data Integrity Errors`计数增加，`Available Spare`阈值告警，表明NVMe SSD存在物理介质性能退化迹象。

### 修复措施

确认根因为存储硬件性能退化后，制定并执行修复方案。

**修复操作**:

- 1. 立即联系基础设施团队，提供磁盘性能监控和SMART告警数据，申请更换故障NVMe SSD。
- 2. 在硬件更换前，作为临时缓解措施，通过`cm_ctl switchover -n <备节点ID>`执行计划内主备切换，将业务流量切换到备库，以隔离故障硬件的影响。
- 3. 更换新硬盘后，使用`gs_basebackup`从新主库重建原故障节点，恢复主备高可用架构。
- 4. 将存储硬件健康度监控（如SMART关键指标）纳入日常巡检项。
