# 批量数据导入引发存储I/O瓶颈，导致查询排队与线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 多个并发任务（如批量数据导入、全表扫描查询）同时向存储系统发起大量I/O请求，超出后端磁盘阵列的处理能力，导致I/O请求在存储队列中排队等待，表现为操作系统监控中磁盘await指标持续处于高位。
- **OB-028** → **OB-004**: 高I/O等待时间直接导致所有依赖磁盘读写的数据库操作（如数据页读取、WAL写入、临时文件读写）的执行时间显著增加，进而使得应用端感知的查询响应时间（RT）异常升高。
- **OB-004** → **OB-014**: 查询响应时间变慢，导致每个查询占用数据库工作线程（worker thread）的时间变长。当新的连接请求持续到达时，由于活跃线程数已达到配置上限（max_connections或线程池大小），新请求无法立即获得工作线程，只能在队列中等待，形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点连接池队列积压，大量应用连接请求超时或被拒绝。通过gsql连接数据库执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库内部活动状态和资源使用情况。

**观察到的现象**: OB-004, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'waiting' ORDER BY count DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示大量连接状态为‘active’，但查询内容各异，无明显锁等待事件（如wait_event不集中）。2. 操作系统层面，CPU使用率约60%，未饱和。但iostat显示数据盘（/dev/sdb）的await指标持续在200ms以上，util接近100%。3. 通过gsql执行一个简单COUNT(*)查询，耗时从平时的毫秒级变为数秒。

**考虑的假设**: B2-RC-01, B4-RC-02
**排除的假设**: B2-RC-01: 检查pg_locks和pg_stat_activity，未发现大量行锁等待或典型的锁阻塞链。, B4-RC-02: 虽然存在慢查询，但根本原因是I/O慢，而非查询本身复杂。且线程池积压是结果，不是初始原因。

### 根因确认 [T+15m]

深入分析高I/O等待的源头。

**确认根因**: B2-RC-02
**证据**: 1. 使用`iotop`命令发现，除了数据库进程（gaussdb），还有多个`gs_dump`进程和业务应用的数据批处理脚本进程正在高频率读写数据库所在磁盘。2. 查询`dbe_perf.session_stat_activity`，确认存在多个长时间运行的、涉及大表全表扫描的报表查询和两个使用`COPY FROM`命令进行大数据量导入的会话。3. 结合业务确认，当前时段正是定时的数据批处理窗口，多个任务并发执行，挤占了共享存储的I/O带宽。存储监控显示阵列前端端口带宽利用率已达95%。

### 修复措施

协调业务，错峰执行高I/O负载任务，并优化相关查询。

**修复操作**:

- 1. 立即与业务方沟通，暂停非紧急的批量数据导入任务（gs_dump和COPY FROM）。
- 2. 对仍在运行的报表查询，建议业务方增加时间过滤条件，避免全表扫描。
- 3. 规划将高I/O负载的批处理任务调整至业务低峰期执行。
- 4. 监控存储阵列性能，评估是否需要升级或优化存储配置。
