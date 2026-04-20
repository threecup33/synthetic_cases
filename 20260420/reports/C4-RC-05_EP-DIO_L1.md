# 主库磁盘I/O等待率持续告警，根因为存储硬件性能退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `checkpoint_timeout` = `15min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）因长期磨损或固件问题，其内部读写延迟（如响应时间、队列深度处理能力）出现不可逆的劣化，导致数据库发起的I/O请求在存储设备侧的处理时间显著增加。
- **OB-031** → **OB-028**: 存储设备自身读写延迟的突增，直接导致操作系统层面监控到的磁盘I/O等待时间（await）持续处于高位，因为数据库进程在发起read/write系统调用后，需要等待更长时间才能从存储设备获得响应。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主数据库节点磁盘I/O等待率（await）持续超过50ms的告警，持续时间超过30分钟。同时，业务侧反馈部分查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+15m]

登录主库节点，首先检查数据库内部是否有异常I/O活动。使用gsql连接数据库，查询当前活跃会话和I/O相关的统计信息。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement WHERE query LIKE '%seq scan%' ORDER BY total_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM dbe_perf.stat_all_tables ORDER BY seq_tup_read DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SHOW shared_buffers; SHOW work_mem; SHOW checkpoint_timeout;"
```

```sql
iostat -xmt 1 10
```

**关键发现**: 1. 数据库内未发现异常的全表扫描或大量临时文件生成。活跃会话的等待事件多为 'IO: DataFileRead'。2. iostat命令显示，对应数据盘的await指标持续在80-120ms高位，而util（利用率）仅为30%-40%，这与高负载导致的I/O饱和（util接近100%）特征不符。avgqu-sz（平均队列长度）较低。3. 数据库关键内存参数（shared_buffers, work_mem）配置合理，未发现明显配置错误。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03, C4-RC-05
**排除的假设**: C4-RC-01 (随机读负载突增): 排查期间业务负载平稳，且pg_stat_statements未发现新的高I/O消耗查询模式。, C4-RC-02 (checkpoint期间full_page_writes致I/O突发): 检查pg_stat_bgwriter，最近checkpoint间隔正常，未发现buffers_checkpoint或buffers_clean异常激增。且告警为持续性，非周期性突发。, C4-RC-03 (shared_buffers过小致cache miss频繁): shared_buffers配置为32GB，对于主要业务表的热数据规模是充足的。查询pg_stat_database显示blk_read_time/ blks_hit比率在历史正常范围内，未出现显著恶化。

### 根因确认 [T+45m]

排除了数据库内部原因后，怀疑存储子系统问题。进一步使用fio工具进行底层基准测试，并与历史基准数据对比。同时检查存储设备SMART信息。

**确认根因**: C4-RC-05
**证据**: 1. 使用fio进行4K随机读测试（fio --name=test --ioengine=libaio --rw=randread --bs=4k --numjobs=1 --size=1G --runtime=60 --time_based），测得平均延迟高达15ms，而三个月前的历史基准数据为0.8ms。2. 检查磁盘SMART信息（smartctl -a /dev/sdb），发现Media_Wearout_Indicator已降至10%，并记录有大量重分配扇区计数（Reallocated_Sector_Count）和端到端错误（End-to-End_Error）。这明确指向SSD硬件因磨损导致性能严重退化。

### 修复措施

硬件性能退化不可逆，需更换存储设备。制定计划进行主备切换和数据迁移。

**修复操作**:

- 1. 联系基础设施团队，申请更换故障SSD盘。
- 2. 在业务低峰期，使用gs_ctl进行主备切换，将业务流量切至备库。
- 3. 对原主库节点进行下线，更换新SSD。
- 4. 使用gs_basebackup从新主库（原备库）重建故障节点作为新备库。
- 5. 切换完成后，对新存储设备建立性能基线监控。
