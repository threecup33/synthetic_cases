# 存储硬件性能退化引发高I/O等待，连锁反应导致CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）性能退化，导致其内部处理I/O请求的延迟（如读写延迟、队列深度处理能力）显著增加，表现为存储层面的延迟突增。
- **OB-031** → **OB-028**: 存储设备自身的读写延迟（如SSD的4K随机读写延迟）升高，直接导致操作系统层面观测到的磁盘I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-004**: 数据库查询执行过程中，需要从磁盘读取数据页或写入WAL日志，高I/O等待时间导致这些操作被阻塞，使得查询的整体响应时间异常升高。
- **OB-004** → **OB-005**: 查询响应时间升高到一定程度，从用户或监控视角看，大量查询长时间处于‘running’状态，但实际进展缓慢，表现为语句hang。
- **OB-005** → **OB-016**: 大量查询因等待I/O而长时间处于活动状态，这些活动进程（包括后端进程和等待I/O的内核线程）持续占用CPU进行上下文切换和I/O调度，导致系统整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-004, OB-005
- 排除证据: 通过查询 dbe_perf.statement_history 和 pg_stat_statements，发现近期业务SQL模式、并发度和数据访问量（如扫描行数）与历史基线相比无明显变化，排除了应用层负载突增的可能。同时，检查 pg_stat_user_tables 也未发现特定表的扫描次数有异常激增。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主库节点CPU使用率持续超过95%，持续时间超过15分钟。通过gsql连接数据库，在dbe_perf.session_info中观察到大量活跃查询，状态为‘active’，但执行时间远超平时。

**观察到的现象**: OB-016, OB-018, OB-005

### 排查过程 [T+10m]

首先怀疑是业务负载突增或SQL执行计划劣化。检查当前活动会话和近期慢SQL。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_info WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT query, calls, total_time, mean_time, rows FROM pg_stat_statements ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, idx_scan FROM pg_stat_user_tables ORDER BY seq_scan DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃查询是常规业务SQL，其执行计划（通过EXPLAIN ANALYZE验证）与历史一致，并未发生突变（OB-003未出现）。表扫描频率与历史持平。初步排除SQL性能退化（B1类）和负载突增（C4-RC-01）的假设。

**考虑的假设**: B1-RC-01, B1-RC-03, C4-RC-01
**排除的假设**: C4-RC-01：业务负载模式未变，扫描量未激增。

### 排查过程 [T+25m]

将排查重点转向系统资源。使用操作系统命令检查I/O状态，并查询数据库I/O相关统计信息。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT pg_stat_get_db_conflicts(oid) AS conflicts, pg_stat_get_db_deadlocks(oid) AS deadlocks, * FROM pg_stat_database WHERE datname = current_database();"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

**关键发现**: iostat显示数据盘（/dev/sdb）的await指标持续在150ms以上，util接近100%。而数据库的checkpoint频率（checkpoints_req）正常，未异常升高（排除OB-021）。这表明I/O子系统存在瓶颈，且非数据库内部触发。

**考虑的假设**: C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-02：checkpoint频率正常，bgwriter统计无异常。C4-RC-03：shared_buffers配置32GB，对于工作集远未达到频繁换出的程度。

### 根因确认 [T+40m]

怀疑存储硬件本身问题。进一步使用更底层的工具检查磁盘健康状态和性能基准。

**执行的命令**:

```sql
smartctl -a /dev/sdb
```

```sql
fio --name=randread --ioengine=libaio --iodepth=32 --rw=randread --bs=4k --direct=1 --size=1G --numjobs=1 --runtime=60 --time_based --group_reporting
```

```sql
对比历史fio基准测试报告
```

**确认根因**: C4-RC-05
**证据**: 1. smartctl显示磁盘（SSD）的‘Media_Wearout_Indicator’已降至10%，‘Available_Reservd_Space’告警。2. 现场执行的fio 4K随机读测试，其IOPS和延迟（latency）指标相比3个月前同机的基准测试报告，性能下降超过70%，平均读延迟从0.3ms升至1.2ms。这直接证实存储硬件性能已严重退化。

### 修复措施

硬件问题需更换磁盘。制定计划在维护窗口进行主备切换和磁盘更换。

**修复操作**:

- 1. 立即联系硬件运维团队，准备同型号新SSD。
- 2. 在业务低峰期，使用 cm_ctl switchover 进行主备切换，将业务流量切至备库。
- 3. 对原主库节点进行关机，更换故障SSD，重新安装操作系统和数据库软件。
- 4. 使用 gs_basebackup 从新主库（原备库）重建该节点作为新备库，加入集群。
- 5. 验证新备库同步正常后，规划下一次维护窗口切换回原架构。
- 6. 建立定期存储性能健康检查机制，将smartctl和fio基准测试纳入巡检。
