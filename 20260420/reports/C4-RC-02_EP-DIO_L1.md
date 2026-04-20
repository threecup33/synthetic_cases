# 主库checkpoint期间因full_page_writes导致磁盘I/O突发性饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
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
  - `full_page_writes` = `on`
  - `checkpoint_timeout` = `5min`
  - `max_wal_size` = `16GB`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-02** → **OB-021**: 由于full_page_writes参数开启，checkpoint期间需要将每个脏页的完整映像写入WAL日志，导致WAL日志量激增，checkpoint进程需要刷写大量脏页到磁盘，从而显著增加了checkpoint的I/O负载和持续时间，表现为checkpoint频率异常高。
- **OB-021** → **OB-028**: 频繁且高强度的checkpoint操作与业务查询的I/O请求在存储设备上形成激烈争抢，导致磁盘队列深度增加，平均I/O等待时间（await）持续处于高位，系统整体I/O延迟升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，持续时间超过10分钟。同时，业务反馈部分查询响应时间出现周期性抖动。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主库节点，使用iostat命令确认磁盘await指标持续在60-80ms高位，%util接近100%。通过gsql连接数据库，查询当前活跃会话和后台进程状态。

**观察到的现象**: OB-021, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY backend_start DESC;"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, checkpoint_write_time, checkpoint_sync_time, buffers_checkpoint, maxwritten_clean FROM dbe_perf.stat_bgwriter;"
```

**关键发现**: 1. iostat显示磁盘await持续高位，写请求队列深度（avgqu-sz）周期性飙升。2. pg_stat_activity显示大量查询处于‘active’状态，但无明显锁等待。3. dbe_perf.stat_bgwriter显示近期checkpoints_req（请求的检查点）数量显著增加，checkpoint_write_time和buffers_checkpoint值很高。

**考虑的假设**: C4-RC-01, C4-RC-03, C4-RC-05
**排除的假设**: C4-RC-01（随机读负载突增）：检查pg_stat_statements未发现新的或突增的全表扫描查询，且iostat显示写负载（wkB/s）是主要压力来源，而非读负载。, C4-RC-03（shared_buffers过小）：shared_buffers配置为32GB，对于当前业务负载评估是充足的，且未观察到cache命中率有异常下降。, C4-RC-05（存储硬件性能退化）：检查存储阵列监控，未发现硬件告警，且历史性能基线对比显示，仅在特定时间段（与checkpoint周期吻合）出现性能瓶颈，非持续退化。

### 根因确认 [T+20m]

结合checkpoint频率高和I/O写负载突增的现象，怀疑与checkpoint机制本身有关。进一步检查WAL日志生成速率和数据库关键参数。

**确认根因**: C4-RC-02
**证据**: 1. 查询当前参数：`gsql -d postgres -c 'SHOW full_page_writes;'` 结果为 `on`。2. 分析WAL日志生成：在checkpoint周期内，通过对比`pg_current_wal_lsn()`发现WAL日志段切换异常频繁。3. 综合证据：在`full_page_writes=on`的情况下，数据库在checkpoint后第一次修改某个数据页时，需要将整个页（8KB）写入WAL，而不是仅写入修改的元组。当前业务存在大量分散的数据页更新，导致checkpoint后产生海量的全页写WAL记录。这些WAL记录以及checkpoint自身刷脏页的操作，共同引发了周期性的、高强度的磁盘写I/O突发，直接导致磁盘I/O等待率（OB-028）飙升。checkpoint因需要处理大量数据而变慢、变频繁（OB-021），是这一因果链中的关键中间现象。

### 修复措施

权衡数据安全与I/O性能后，采取优化措施。

**修复操作**:

- 评估业务连续性要求后，在业务低峰期通过gsql执行：`ALTER SYSTEM SET checkpoint_timeout = '10min';` 以降低checkpoint频率，分散I/O压力。
- 评估存储可靠性（如是否使用带掉电保护缓存的RAID卡或全闪存阵列）后，在充分测试和评估风险的前提下，考虑在另一个维护窗口将`full_page_writes`设置为`off`。命令：`ALTER SYSTEM SET full_page_writes = off;` （注：此操作需重启生效，且仅在确保存储能防止部分页写入（torn page）风险时才可进行）。
- 增加`max_wal_size`至`32GB`，为WAL日志提供更多空间，减少因WAL空间不足而触发紧急checkpoint的可能。
- 重启数据库实例使部分参数生效，并持续监控磁盘I/O await指标。
