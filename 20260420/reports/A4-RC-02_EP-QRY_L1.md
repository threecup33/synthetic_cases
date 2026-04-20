# CN节点磁盘满导致集群查询响应时间异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点数据盘被大量临时文件或日志占满，导致磁盘使用率监控告警触发。
- **OB-024** → **OB-004**: CN节点磁盘满导致其无法写入新的WAL日志，所有需要写WAL的事务（包括部分查询的内部操作）均被阻塞，等待磁盘空间释放，表现为所有查询响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统显示业务应用大量SQL查询超时告警，用户投诉系统响应缓慢。通过gsql连接CN节点执行简单查询，发现响应时间从正常的毫秒级上升到数十秒甚至超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先怀疑是集群负载或网络问题。登录CN节点，检查集群状态和活跃会话。

**观察到的现象**: OB-018

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

**关键发现**: cm_ctl显示所有DN节点状态正常。pg_stat_activity显示大量会话状态为'active'，但查询语句本身并不复杂。wait_events视图显示排名第一的等待事件为'DataFileWrite'和'WalWrite'，等待时间异常高。这指向存储I/O问题。

**考虑的假设**: C4-RC-01, C4-RC-05
**排除的假设**: C4-RC-01 (随机读负载突增)：检查系统监控，未发现业务有突发的随机读负载。, C4-RC-05 (存储硬件性能退化)：检查同一存储池的其他节点（如DN），I/O延迟正常，排除了共享存储硬件整体退化。

### 根因确认 [T+15m]

聚焦于CN节点本地存储。检查CN节点的磁盘空间和WAL目录。

**确认根因**: A4-RC-02
**证据**: 执行命令 `df -h /gaussdb/data` 发现CN数据盘使用率为100%。进一步定位大文件，发现pg_xlog（WAL）目录大小异常，但并非唯一原因。检查pg_log目录发现大量未轮转的日志文件。根本原因是日志清理策略失效，导致日志文件无限增长占满磁盘。磁盘满后，CN进程尝试写入WAL时失败，所有需要保证持久化的事务均被挂起，表现为查询无响应。通过 `gsql -d postgres -c 'SELECT * FROM pg_stat_archiver;'` 发现last_failed_wal和last_failed_time有记录，归档因磁盘满失败。

### 修复措施

紧急清理磁盘空间并修复日志配置。

**修复操作**:

- 1. 临时清理CN节点上过期的日志文件（如pg_log下7天前的日志），释放部分磁盘空间。
- 2. 磁盘空间释放后，CN节点的WAL写入恢复，阻塞的查询陆续完成。
- 3. 修改CN节点的日志管理配置（如log_filename，log_rotation_age，log_rotation_size），确保日志自动轮转和清理。
- 4. 设置磁盘空间监控告警，阈值调整至90%。
