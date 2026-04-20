# shared_buffers配置过小导致磁盘I/O等待高企

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`
  - `checkpoint_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-03** → **OB-004**: shared_buffers配置过小，导致数据库无法在内存中缓存足够的热点数据页。当查询需要访问这些数据时，无法从内存缓冲区命中，必须频繁地从磁盘读取，从而显著增加了查询的物理I/O开销，导致响应时间升高。
- **OB-004** → **OB-028**: 大量查询因无法命中缓存而需要从磁盘读取数据，导致磁盘I/O请求队列积压。操作系统层面的iostat监控显示磁盘设备的await（平均I/O等待时间）指标持续处于高位，表明磁盘子系统成为瓶颈，无法及时响应数据库的I/O请求。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，使用iostat命令确认主库所在服务器的数据盘（/dev/sdb）await指标持续超过200ms，远高于正常基线（<20ms）。同时，业务侧反馈多个核心查询的响应时间从平时的秒级增长到数十秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA首先怀疑是存储硬件问题或并发写入导致。检查系统负载和后台进程。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' AND wait_event LIKE '%IO%';"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

**关键发现**: iostat显示磁盘util接近100%，await高达250ms，但读写吞吐量（r/s, w/s）并未达到硬件极限。pg_stat_activity显示大量活跃查询，其等待事件多为'DataFileRead'。未发现大量写入或checkpoint相关的等待事件。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-05
**排除的假设**: C4-RC-01：检查pg_stat_statements未发现新出现的高频随机读查询模式。, C4-RC-02：检查pg_stat_bgwriter和最近checkpoint时间，未发现异常。checkpoint_segments配置合理。, C4-RC-05：联系存储管理员，确认近期无硬件变更或性能降级报告，同一存储上的其他系统I/O正常。

### 根因确认 [T+30m]

排除硬件和并发写入后，DBA将注意力转向数据库内部缓存效率。检查缓冲区命中率和相关配置。

**确认根因**: C4-RC-03
**证据**: 使用gsql查询数据库缓冲区命中率：`SELECT sum(blks_hit)*100/(sum(blks_hit)+sum(blks_read)) AS hit_ratio FROM dbe_perf.statio_all_tables;` 结果显示整体缓冲区命中率仅为65%，远低于健康阈值（>99%）。进一步检查关键业务表的缓存情况，命中率更低。检查postgresql.conf配置文件，发现shared_buffers参数仅设置为128MB，而服务器物理内存为64GB。此配置严重不足，导致数据库无法有效缓存数据，几乎所有查询都需要访问磁盘，引发I/O队列拥堵和响应时间飙升。

### 修复措施

动态调整shared_buffers参数并观察效果，后续修改配置文件永久生效。

**修复操作**:

- 在业务低峰期，通过gsql连接数据库，动态调整shared_buffers参数（需重启生效，此处先评估）：`gsql -d postgres -c 'ALTER SYSTEM SET shared_buffers TO \'8GB\';'`
- 由于ALTER SYSTEM SET shared_buffers需要重启，制定维护窗口计划。
- 在维护窗口中，使用gs_ctl重启主库实例：`gs_ctl restart -D /gaussdb/data/dn1 -M primary`
- 重启后，持续监控磁盘I/O await和数据库缓冲区命中率。命中率上升至99.5%，磁盘await下降至5ms以下，查询响应时间恢复正常。
- 将备库的shared_buffers配置也同步修改。
