# 内存配置超限引发swap风暴，间接导致主备复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `work_mem` = `256MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-06** → **OB-020**: shared_buffers和work_mem静态配置总和超过物理内存上限，导致数据库进程内存需求远超可用物理内存。操作系统被迫将大量活跃内存页交换（swap）到磁盘，以维持进程运行，表现为swap使用率持续上升。
- **OB-020** → **OB-031**: 持续高swap使用率意味着大量内存页需要与磁盘进行换入换出操作，这严重挤占了存储I/O带宽，并引入了额外的磁盘寻址延迟。数据库正常的WAL写入、数据页读写等I/O操作因此排队等待，导致存储读写延迟（await）突增。
- **OB-031** → **OB-034**: 主库的WAL sender进程需要将WAL日志写入本地存储并发送给备库。由于存储读写延迟突增，WAL的本地写入和读取变得异常缓慢，导致WAL日志生成和发送速率下降。备库的WAL receiver和apply进程因此无法及时获取并应用WAL，复制延迟（sent_lsn与replay_lsn的差距）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟持续升高，已超过10分钟，且延迟量（sent_lsn - replay_lsn）仍在不断扩大。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先检查主备网络和备库回放状态。通过gsql连接主库，查询复制状态和备库健康状况。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_stat_replication;"
```

```sql
ssh standby_node "gs_ctl query -D /gaussdb/data"
```

**关键发现**: 主库WAL sender进程状态正常，连接未断开。备库处于streaming状态，但replay_location增长极其缓慢。备库gs_ctl查询显示实例运行正常，无错误日志。初步排除网络中断和备库进程异常。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01（网络带宽不足）：主备间网络监控显示带宽使用率不足30%，未达上限。, E1-RC-03（大事务致WAL突增）：查询pg_current_xlog_location变化速率正常，未发现特大事务。, E1-RC-02（备库I/O能力不足）：备库磁盘监控iostat显示utilization不高，但await指标异常高，达数百毫秒。这提示问题可能出在主库的WAL生成或发送环节。

### 根因确认 [T+25m]

将排查重点转回主库。检查主库操作系统资源状态，发现严重的内存和I/O问题。

**确认根因**: A1-RC-06
**证据**: 1. 在主库执行 `free -h` 和 `vmstat 2`，发现swap分区使用率高达80%且持续增长（OB-020）。2. 执行 `iostat -x 2`，发现主库数据盘await指标持续在500ms以上（OB-031）。3. 计算数据库内存配置：shared_buffers=32GB，work_mem=256MB，max_connections=1000。理论上，仅work_mem在极端并发下就可能需要 256MB * 1000 ≈ 250GB，远超该物理服务器64GB的总内存。结合 `top` 查看，gaussdb进程RES内存占用高且VIRT巨大，大量内存页被换出。根本原因是静态内存配置（shared_buffers + 潜在work_mem消耗）严重超出物理内存上限，引发swap风暴，进而拖垮存储I/O，导致WAL处理变慢，复制延迟升高。

### 修复措施

紧急调整数据库内存参数，并重启实例以释放被错误配置占用的过量内存承诺。

**修复操作**:

- 1. 评估业务实际并发和查询模式，将work_mem从256MB调整为16MB：`gs_guc reload -D /gaussdb/data -c "work_mem=16MB"`。
- 2. 评估shared_buffers使用情况，暂时保持32GB（因物理内存64GB，此配置尚可接受，但需观察）。
- 3. 在业务低峰期，重启主库GaussDB实例以使新的work_mem配置生效：`gs_ctl restart -D /gaussdb/data -M primary`。
- 4. 重启后，监控显示swap使用率逐渐下降至5%以下，磁盘await恢复正常（<20ms），主备复制延迟在几分钟内迅速追平。
- 5. 制定长期优化方案：根据实际监控优化max_connections，并考虑升级服务器内存。
