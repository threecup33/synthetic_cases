# 高并发写入场景下因full_page_writes导致周期性I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `checkpoint_timeout` = `5min`
  - `max_wal_size` = `64GB`
  - `full_page_writes` = `on`
  - `wal_log_hints` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-02** → **OB-021**: 由于`full_page_writes`参数开启，checkpoint期间需要将每个脏页的完整映像写入WAL日志以确保崩溃恢复。当业务写入量大时，这导致WAL日志生成量剧增，触发checkpoint的频率显著升高以控制WAL日志大小。
- **OB-021** → **OB-031**: 频繁的checkpoint导致后台写进程（bgwriter）和checkpoint进程需要将大量脏数据页从shared_buffers刷写到磁盘。同时，由于`full_page_writes`开启，WAL日志写入量也同步激增。这两股密集的、同步的磁盘写入流（数据页+WAL）叠加，超过了存储设备的顺序写入吞吐能力，导致磁盘I/O队列深度增加，读写延迟（await）急剧上升。
- **OB-031** → **OB-028**: 存储读写延迟的突增，直接反映在操作系统层面为磁盘I/O等待时间（await）的持续高位。所有依赖磁盘I/O的数据库进程（如backend进程、bgwriter、WAL writer）都因等待I/O完成而阻塞，系统监控工具（如iostat）持续显示高await值。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警。DBA登录主机，使用`iostat -x 1`命令观察，发现数据盘（`/dev/sdb`）的`await`指标持续在200ms以上，远高于平时的5-10ms。同时，`%util`接近100%。数据库整体响应时间变慢，部分前端应用报超时错误。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA首先怀疑是业务查询导致随机读负载激增（C4-RC-01）或存储硬件问题（C4-RC-05）。
1. 通过`gsql`连接数据库，查询`dbe_perf.session_stat_activity`，发现大量活跃会话在执行INSERT/UPDATE操作，但等待事件并非`DataFileRead`，而是`WALWrite`和`BgWriterWrite`。
2. 查询`pg_stat_bgwriter`视图，发现`checkpoints_timed`和`checkpoints_req`在短时间内增长很快，`buffers_checkpoint`和`buffers_clean`数值异常高。
3. 检查`pg_stat_archiver`，发现归档正常，排除归档阻塞导致WAL堆积（C3-RC-01）。
4. 使用`gsql`检查关键I/O相关参数：`SHOW checkpoint_timeout;` (5min)，`SHOW max_wal_size;` (64GB)，`SHOW full_page_writes;` (on)。
5. 观察`pg_current_xlog_location()`和`pg_xlogfile_name_offset()`函数输出，结合`pg_stat_bgwriter`的`checkpoint_time`，确认checkpoint间隔明显短于`checkpoint_timeout`设置，说明是由WAL大小触发的检查点。
关键发现：WAL日志生成速率异常快，且与checkpoint高峰时间完全吻合。

**观察到的现象**: OB-021, OB-031

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
gsql -d postgres -c "SHOW full_page_writes;"
```

```sql
gsql -d postgres -c "SHOW checkpoint_timeout;"
```

```sql
gsql -d postgres -c "SHOW max_wal_size;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

**关键发现**: 1. 系统等待事件集中在WAL写入和后台刷盘。2. checkpoint频率远高于配置的timeout，是由WAL大小触发。3. `full_page_writes`参数为开启状态。4. I/O延迟高峰与checkpoint执行时间点完全同步。

**考虑的假设**: C4-RC-01, C4-RC-05
**排除的假设**: C4-RC-01：等待事件非`DataFileRead`，且活跃会话多为写入操作，排除随机读负载突增。, C4-RC-05：I/O延迟呈现与checkpoint周期同步的规律性高峰，非持续劣化，且其他时段I/O正常，初步排除硬件持续退化。

### 根因确认 [T+30m]

结合业务特征（高并发数据导入）和排查发现，将怀疑点聚焦于`full_page_writes`机制。在checkpoint之后首次被修改的页面，其完整映像需要写入WAL。在高并发写入场景下，大量数据页在checkpoint后首次被修改，导致WAL日志体积暴增，迅速达到`max_wal_size`触发checkpoint。而checkpoint过程本身又需要将大量脏页刷盘，与暴增的WAL写入叠加，形成I/O风暴，导致延迟飙升。通过临时关闭`full_page_writes`（需在业务低峰期并确保有其他崩溃恢复保障，如持续归档）进行验证，观察到checkpoint频率立即下降，I/O延迟高峰消失，确认根因。

**确认根因**: C4-RC-02
**证据**: 1. 时间关联性：`iostat`显示的高await时段与`pg_stat_bgwriter`中记录的checkpoint开始时间精确对应。2. 参数证据：`full_page_writes=on`，且业务为checkpoint后的首次批量写入。3. 排除性验证：临时调整`full_page_writes=off`后（测试环境），I/O延迟周期性高峰立即平复，checkpoint间隔恢复至接近`checkpoint_timeout`设置。

### 修复措施

根本解决需要权衡数据安全与I/O性能。

**修复操作**:

- 1. 短期缓解：在业务允许的时间窗口，分批执行数据导入，避免在单个checkpoint周期内产生海量首次修改的页面。
- 2. 参数优化：评估存储可靠性后，在维护窗口将`full_page_writes`设置为`off`，同时启用`wal_log_hints`作为替代的崩溃安全措施（适用于openGauss）。并考虑适当增大`max_wal_size`，降低checkpoint频率。
- 3. 硬件升级：规划升级存储设备至更高IOPS和带宽的SSD，以承受`full_page_writes`开启时的峰值I/O压力。
- 4. 监控加固：将`pg_stat_bgwriter`的checkpoint频率和`buffers_checkpoint`指标纳入监控，设置基线告警。
