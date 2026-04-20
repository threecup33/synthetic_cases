# 批量导入与备份并发导致存储I/O瓶颈，引发业务查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 数据库主节点上，一个批量数据导入任务（使用COPY命令）和一个全库备份任务（使用gs_basebackup）同时启动，两者均产生大量顺序I/O，与业务查询的随机I/O在存储设备队列中形成严重争抢，导致磁盘I/O等待时间（await）急剧上升。
- **OB-028** → **OB-004**: 存储I/O等待时间（await）的持续高位，导致所有依赖磁盘读写的查询操作（包括索引扫描和表扫描）的物理I/O延迟显著增加，进而使得这些查询的总体响应时间（从毫秒级）异常升高至秒级甚至分钟级。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，多个核心应用的数据库查询响应时间（P95）从平时的50ms内飙升至5秒以上，应用出现大量超时，用户投诉激增。通过gsql连接到数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

初步排查，首先怀疑是锁或慢查询问题。检查pg_stat_activity和锁信息。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.state = 'active';"
```

**关键发现**: 发现大量查询状态为‘active’，但未发现明显的锁等待链（如AccessExclusiveLock）。查询执行时间普遍偏长，但并非卡在某个特定锁上。

**考虑的假设**: B2-RC-01, B1-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞) - 未在锁视图中发现行锁（tuple）的长时间等待。, B1-RC-01 (缺少必要索引) - 查看几个慢查询的执行计划（EXPLAIN ANALYZE），确认其使用了正确的索引，并非全表扫描。

### 根因确认 [T+15m]

排除锁和索引问题后，转向检查系统资源。使用操作系统命令检查磁盘I/O状态，并检查数据库后台进程。

**确认根因**: B2-RC-02
**证据**: 1. 在数据库主节点执行 `iostat -x 1`，发现数据盘（例如 /dev/sdb）的 `%util` 持续接近100%，`await` 指标高达数百毫秒（正常应<20ms），确认存在严重的I/O瓶颈。
2. 使用 `ps aux | grep gaussdb` 和 `gsql` 查询，发现同时存在两个高I/O进程：
   - 一个由ETL发起的 `COPY large_table FROM ...` 进程，正在导入数GB数据。
   - 一个由运维发起的 `gs_basebackup -D /backup/primary -h primary_host -p 5432` 进程，正在进行全量物理备份。
3. 这两个任务均产生大量顺序读写，占满了存储带宽和IOPS，导致业务查询的随机I/O请求在设备队列中长时间排队等待，表现为OB-028（磁盘I/O等待率高）。此I/O延迟直接传导至所有依赖磁盘的查询，最终表现为OB-004（查询响应时间异常升高）。

### 修复措施

立即协调暂停或限速其中一个高I/O任务，并为未来制定资源隔离策略。

**修复操作**:

- 与业务方沟通后，暂停了批量数据导入（COPY）任务。
- 监控 `iostat`，观察到磁盘 `await` 指标在几分钟内迅速下降至正常水平（<10ms）。
- 业务查询响应时间随之恢复正常。
- 后续整改：制定运维窗口期，禁止在业务高峰时段执行gs_basebackup等重I/O操作；考虑对ETL任务进行限流（如使用pg_repack或分批导入）。
