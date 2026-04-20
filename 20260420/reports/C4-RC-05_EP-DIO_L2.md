# 存储硬件性能退化导致数据库查询响应变慢及I/O等待高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=5) |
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
  - `checkpoint_timeout` = `15min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）性能退化，导致其内部处理I/O请求的延迟（如读写延迟、队列深度处理能力）显著增加，表现为数据库层面感知到的存储读写延迟突然升高。
- **OB-031** → **OB-004**: 存储读写延迟是数据库查询执行时间的重要组成部分。当存储延迟突增时，所有依赖磁盘I/O的数据库操作（如数据页读取、WAL写入、临时文件读写）都会变慢，导致查询的整体响应时间异常升高。
- **OB-004** → **OB-028**: 大量查询因等待慢速的I/O完成而堆积，导致操作系统层面的I/O队列（await）增长。监控系统通过iostat等工具观察到磁盘设备的平均等待时间（await）持续处于高位，触发了I/O延迟告警。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警。DBA登录到主数据库节点，通过操作系统命令 `iostat -x 1` 观察到数据盘（`/dev/sdb`）的 `await` 指标持续在 150ms 以上，远高于平时的 5-10ms，`%util` 接近 100%。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先怀疑是数据库内部活动导致I/O压力激增。使用gsql连接数据库，查询当前活跃会话和I/O相关统计。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, backend_start, xact_start, query_start, state, wait_event FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event LIKE '%IO%' OR wait_event LIKE '%BufFile%';"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables ORDER BY seq_tup_read DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

**关键发现**: 1. 发现大量活跃会话的 `wait_event` 为 `DataFileRead` 或 `BufFileRead`，表明在等待数据文件I/O。2. 检查点统计未发现异常激增。3. 全表扫描量未显著高于历史基线。初步排除了因检查点风暴或全表扫描激增导致的I/O压力。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-01：未发现特定表或索引的随机读操作有异常突增。, C4-RC-02：检查点频率和写入量正常，未触发full_page_writes导致的I/O突发。, C4-RC-03：shared_buffers配置合理，且近期未调整，cache miss率未显著变化。

### 根因确认 [T+25m]

排除了数据库软件和配置原因后，DBA将排查重点转向存储硬件和操作系统层。使用 `fio` 工具对数据盘进行基准测试，并与历史性能基线对比。同时，检查存储设备的SMART健康状态。

**确认根因**: C4-RC-05
**证据**: 1. 运行 `fio --name=randread --ioengine=libaio --iodepth=32 --rw=randread --bs=4k --direct=1 --size=1G --numjobs=1 --runtime=60 --time_based --group_reporting` 测试随机读性能，结果显示平均读取延迟高达120ms，而历史基线为0.8ms。2. 运行 `smartctl -a /dev/sdb` 命令，发现SSD的 `Media_Wearout_Indicator` 值为 5%（已严重磨损），`Reallocated_Sector_Ct` 和 `Used_Rsvd_Blk_Cnt_Tot` 数值异常高。3. 操作系统 `dmesg` 日志中发现了该磁盘的I/O错误和重试记录。综合证据表明，存储硬件（SSD）因长期磨损导致性能严重退化，是I/O延迟的根本原因。

### 修复措施

由于是硬件性能退化，需要更换存储设备。制定了在线迁移方案。

**修复操作**:

- 1. 联系基础设施团队，申请更换故障SSD。
- 2. 在业务低峰期，使用 `gs_basebackup -D /new_data_dir -h primary_ip -p port -U replication_user` 在备库上构建一个新的数据目录到新存储。
- 3. 修改备库的 `postgresql.conf` 中 `data_directory` 指向新目录，并重启备库。
- 4. 在主备库同步正常后，执行计划内主备切换（`gs_ctl switchover -D /primary_data_dir`）。
- 5. 将原主库下线，更换其故障SSD，并重新搭建为备库。
- 6. 后续将SSD健康监控纳入日常巡检。
