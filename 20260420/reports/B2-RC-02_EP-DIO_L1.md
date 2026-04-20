# 批量数据加载期间业务查询Hang，根因为存储I/O被并发任务挤占

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-02** → **OB-005**: 存储I/O子系统因大量并发读写任务（如批量数据导入、全表扫描、checkpoint）而饱和，导致后续查询语句在读取数据页或写入WAL日志时，其I/O请求被放入设备队列长时间等待，表现为语句状态持续为running但无实际进展。
- **OB-005** → **OB-028**: 大量并发查询语句因等待I/O而长时间处于running状态，这些语句持续向磁盘发起I/O请求，导致磁盘设备的平均服务时间（svctm）和I/O请求平均等待时间（await）持续处于高位，在操作系统层面（如iostat）观察到磁盘I/O等待率异常高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘I/O等待时间（await）持续超过200ms，远高于正常基线（<20ms）。同时，业务侧反馈部分关键查询响应时间极慢，页面加载超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库活跃会话和慢查询。

**观察到的现象**: OB-005, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, now() - xact_start AS xact_duration FROM pg_stat_activity WHERE state NOT IN ('idle') ORDER BY xact_duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement WHERE query like '%关键业务表%' ORDER BY start_time DESC LIMIT 5;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示有超过30个会话状态为'active'，其查询（涉及多张大表关联）的xact_duration已超过5分钟，但平时执行仅需秒级。2. iostat显示数据盘（/dev/sdb）的util持续在98%以上，await高达350ms，svctm正常（~8ms），说明I/O队列积压严重。3. 同时观察到有多个来自ETL工具的gsql进程，正在执行大批量INSERT INTO ... SELECT操作。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞)：检查锁信息（SELECT * FROM pg_locks WHERE granted = false;）未发现大量行锁等待。业务查询涉及的表与ETL任务写入的表不同，无直接锁冲突。

### 根因确认 [T+15m]

进一步分析存储层负载来源，确认I/O瓶颈的根源。

**确认根因**: B2-RC-02
**证据**: 1. 使用pidstat -d 1追踪进程级I/O，发现高I/O写入的进程主要是多个执行批量INSERT的gsql进程（ETL任务），高I/O读取的进程主要是那些Hang住的业务查询进程。2. 检查数据库后台活动：未发现异常checkpoint（检查pg_stat_bgwriter）。3. 综合判断：ETL批量加载任务产生大量顺序写I/O和WAL日志写I/O，同时并发的大量全表扫描业务查询产生大量随机读I/O。两者共同挤占了共享存储子系统的I/O带宽和队列深度，导致所有I/O请求（包括业务查询读取数据页）的等待时间急剧上升，从而引发业务查询Hang住。

### 修复措施

协调资源使用，缓解I/O争抢。

**修复操作**:

- 1. 与业务方协调，立即暂停非紧急的批量ETL数据加载任务，使用cm_ctl工具向ETL应用发送信号或由应用端停止作业。
- 2. 对必须运行的批量任务，在业务低峰期执行，并评估是否可增加work_mem以减少临时文件I/O，或使用COPY命令替代INSERT ... SELECT以提升效率。
- 3. 监控磁盘I/O指标（await, util），确认在ETL任务暂停后，I/O等待时间迅速下降至正常水平，Hang住的业务查询在几分钟内陆续完成。
- 4. 长期规划：评估存储硬件性能（IOPS、带宽），考虑对读写密集型业务使用更高性能的SSD，或对数据库进行物理读写分离（将报表类查询路由至备库）。
