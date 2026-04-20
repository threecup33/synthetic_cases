# 高并发短查询导致主库CPU持续饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-02_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-02 — 高并发短查询CPU争抢 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=5) |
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
  - `thread_pool_attr` = `'16,2,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C1-RC-02** → **OB-017**: 大量并发短查询同时到达数据库，每个查询都需要CPU资源进行解析、优化和执行，导致系统负载队列中等待CPU调度的任务数激增，超过了物理CPU核心数。
- **OB-017** → **OB-018**: 高负载导致CPU调度延迟，大量查询虽然处于‘active’状态（正在执行），但由于CPU资源饱和，其实际执行进度缓慢，无法快速完成，因此在pg_stat_activity视图中持续堆积。
- **OB-018** → **OB-016**: 大量处于‘active’状态的查询持续竞争CPU时间片，导致CPU核心始终处于高利用率状态，系统监控显示CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录主节点，首先检查系统负载和数据库活动会话。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
uptime
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: 系统load average达到24（服务器为16核）。数据库活动会话数超过300，其中绝大部分（约280个）状态为‘active’。

**考虑的假设**: C1-RC-01, C1-RC-03, C1-RC-02
**排除的假设**: C1-RC-01：检查dbe_perf.statement_history未发现大量全表扫描语句。, C1-RC-03：检查pg_stat_activity，autovacuum工作进程数量正常（2个），且其CPU占用不高。

### 根因确认 [T+15m]

进一步分析活动会话中的SQL特征，确认CPU争抢来源。

**确认根因**: C1-RC-02
**证据**: 执行 `gsql -d postgres -c "SELECT query, application_name, client_addr FROM pg_stat_activity WHERE state = 'active' LIMIT 20;"` 发现大量来自同一应用（application_name='webapp'）的简单SELECT点查语句，结构类似但参数不同。结合应用日志确认，此时正进行一轮高并发压力测试，每秒向数据库发起超过500个简单查询。这些查询本身执行计划高效（使用索引），但极高的并发数导致CPU成为瓶颈。

### 修复措施

与应用团队协调，调整压力测试策略，并优化数据库连接和查询模式。

**修复操作**:

- 1. 临时与应用方沟通，暂停异常高并发的压力测试任务。
- 2. 建议应用端引入连接池，并考虑对极短周期内的同类查询进行合并或缓存，降低数据库QPS。
- 3. 监控CPU使用率和活动会话数，确认在压力源停止后，指标恢复正常。
