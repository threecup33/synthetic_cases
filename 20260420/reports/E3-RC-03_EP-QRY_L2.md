# 备库扩容操作引发主库查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-03** → **OB-024**: 运维操作（如gs_basebackup创建备库）需要将主库数据文件复制到目标节点。目标节点磁盘空间不足，导致数据文件写入缓慢，磁盘I/O队列积压，系统监控显示磁盘使用率（尤其是I/O等待）持续超过阈值。
- **OB-024** → **OB-005**: 磁盘I/O队列积压导致所有依赖磁盘读写的数据库操作（包括查询）的I/O请求被阻塞。在pg_stat_activity中，这些查询的状态保持为‘active’，但等待事件显示为‘IO’或‘DataFileRead’，长时间无进展。
- **OB-005** → **OB-004**: 大量查询因等待I/O而长时间处于running状态，无法返回结果。从应用视角看，这些查询的端到端响应时间（从发送到收到结果）异常升高，最终触发应用侧超时或用户投诉。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心业务多个查询响应时间从毫秒级飙升至数十秒，大量请求超时。通过监控大盘初步观察，数据库主节点负载异常。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，检查当前活动会话和系统状态。

**观察到的现象**: OB-005, OB-024

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state='active');"
```

```sql
top -c -u omm
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示大量活跃查询状态为‘active’，等待事件多为‘IO’和‘DataFileRead’。2. 操作系统层面，iostat显示磁盘设备（/dev/sdb）的util持续在95%以上，await指标高达数百毫秒。3. 通过‘df -h’检查，发现数据盘使用率已达98%。

**考虑的假设**: B1-RC-01, B2-RC-02, C4-RC-01
**排除的假设**: B1-RC-01：检查慢查询执行计划，未发现全表扫描突变。B2-RC-02：存储子系统I/O高是现象，非初始根因。C4-RC-01：硬件性能退化可能性低，因之前性能正常，且iostat显示写流量异常高。

### 根因确认 [T+20m]

DBA进一步排查高磁盘I/O的源头。发现有一个异常的gs_basebackup进程正在运行，占用了大量磁盘写带宽。

**确认根因**: E3-RC-03
**证据**: 1. 执行 `ps aux | grep gaussdb` 和 `ps aux | grep basebackup`，发现一个由运维发起的 `gs_basebackup -D /gaussdb/data_bak -h 主库IP -p 26000 -U replication` 进程正在运行，其目标路径 `/gaussdb` 与主库数据目录 `/gaussdb/data` 在同一物理磁盘上。2. 该备份操作旨在为新增备节点准备数据目录，但未预先检查目标磁盘的剩余空间和I/O负载能力。3. 目标磁盘（/dev/sdb）剩余空间仅2%，且gs_basebackup的持续全量写操作与业务查询的读操作产生严重I/O争抢，导致所有I/O密集型操作性能雪崩。

### 修复措施

立即停止占用资源的运维操作，并规划在业务低峰期使用独立存储进行备库搭建。

**修复操作**:

- 使用 `kill -TERM <gs_basebackup_pid>` 终止正在进行的gs_basebackup进程。
- 清理 `/gaussdb/data_bak` 目录下的临时备份文件，释放磁盘空间。
- 监控磁盘I/O等待和查询响应时间，确认指标恢复正常。
- 制定运维规范：执行gs_basebackup等重I/O操作前，必须检查目标节点磁盘空间、I/O负载，并安排在维护窗口进行。
