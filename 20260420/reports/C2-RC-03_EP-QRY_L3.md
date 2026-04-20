# 长连接内存泄漏引发swap风暴导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-03** → **OB-020**: 应用连接池中的长连接存在内存泄漏，导致数据库进程（如gsql后端进程）占用的内存持续增长，物理内存耗尽后，操作系统开始频繁使用swap空间，swap使用率持续上升。
- **OB-020** → **OB-028**: swap使用率持续高位，导致大量内存页需要在物理内存和swap磁盘之间交换，磁盘I/O等待队列变长，磁盘I/O等待时间（await）持续升高。
- **OB-028** → **OB-005**: 高磁盘I/O等待导致所有需要读写磁盘的操作（如全表扫描、索引扫描、WAL写入）都变得极其缓慢，查询语句长时间处于running状态但无实际进展。
- **OB-005** → **OB-012**: 长时间运行的语句会持有锁（如行锁、表锁），其他需要相同锁的语句会进入等待队列。由于持有锁的语句因I/O问题进展极慢，等待锁的时间超过了数据库配置的lock_timeout，导致锁等待超时错误。
- **OB-012** → **OB-004**: 大量查询因锁等待超时而失败或重试，即使成功的查询也因I/O瓶颈而变慢，从应用视角看，整体查询响应时间异常升高，用户体验下降。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: DBA检查了postgresql.conf，发现shared_buffers配置为32GB，而服务器总内存为128GB，占比25%，属于合理范围。同时，通过`free -m`和`cat /proc/meminfo`观察，发现并非shared_buffers占用导致OS cache被挤占，而是大量内存被标记为进程的RSS（Resident Set Size）且持续增长，最终被交换到swap。这表明是进程自身内存使用问题，而非静态配置过高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个业务模块的查询响应时间（P99）在近两小时内从几十毫秒飙升到数秒甚至超时。用户投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先登录主库，检查当前活动会话和系统资源。

**观察到的现象**: OB-018, OB-017, OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
top -b -n 1 | head -20
```

```sql
free -m
```

```sql
iostat -x 1 5
```

**关键发现**: 发现大量会话处于‘active’状态（OB-018）。CPU使用率不高（约40%），但load average（约15）远超CPU核数（8核）（OB-017）。内存使用显示物理内存几乎耗尽，swap使用率高达80%且持续增长（OB-020）。iostat显示磁盘await持续在200ms以上（OB-028）。

**考虑的假设**: C2-RC-01, C2-RC-03
**排除的假设**: C2-RC-01：检查shared_buffers配置为32GB，服务器内存128GB，占比合理。通过`cat /proc/meminfo`分析，发现大量内存被进程RSS占用，而非被shared_buffers或OS cache占用，排除此假设。

### 根因确认 [T+45m]

DBA深入分析内存占用和慢查询。怀疑是某个进程内存泄漏。

**确认根因**: C2-RC-03
**证据**: 1. 使用`ps aux --sort=-rss | head -20`发现多个gsql后端进程RSS异常高（>5GB），远超正常范围。2. 通过`gsql`连接，查询`dbe_perf.session_memory_detail`视图，定位到几个特定的应用连接（来自同一IP和用户），其会话内存上下文（如`CacheMemoryContext`）占用巨大且持续增长。3. 与应用团队确认，这些连接来自一个使用了长连接池的微服务，该服务最近更新了一个版本，其中包含一个存在缺陷的存储过程，该过程在循环中未正确释放游标或临时结果集，导致会话内存上下文不断累积。4. 观察这些高内存会话的创建时间，发现它们已持续运行超过24小时，与内存增长的时间线吻合。

### 修复措施

修复内存泄漏问题并恢复服务。

**修复操作**:

- 1. 与应用团队协作，紧急回滚有缺陷的微服务版本至上一个稳定版本。
- 2. 在业务低峰期，使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = '有问题的应用名' AND state = 'idle'`，谨慎终止部分已确认的问题长连接。
- 3. 建议应用团队修复存储过程逻辑，确保游标和临时内存的正确释放。
- 4. 临时增加swap空间以缓解当前压力，并监控内存和swap使用率逐渐恢复正常。
- 5. 考虑在数据库层面为特定用户或应用设置`session_memory_limit`，防止单个会话内存无限膨胀。
