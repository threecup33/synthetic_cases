# 应用连接池配置错误导致主库CPU饱和与查询RT飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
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
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `cpu_cores` = `32`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-10** → **OB-016**: 应用层连接池配置不当，导致短时间内向数据库主节点（Primary）建立了远超正常数量的并发连接。每个连接上的查询都在竞争CPU资源，导致系统CPU使用率被大量并发查询推高至饱和状态。
- **OB-016** → **OB-004**: CPU资源饱和后，每个查询请求都需要在操作系统的运行队列中等待调度，获取CPU时间片的等待时间显著增加。这直接导致每个查询的执行时间（包括解析、优化、执行）都被拉长，表现为查询响应时间（RT）异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，显示核心交易接口平均响应时间（RT）从平时的50ms左右飙升至2秒以上，大量用户投诉操作超时。DBA登录数据库主节点，通过gsql执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先怀疑是慢查询或锁等待导致。检查当前活动会话和锁信息。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, locktype, mode, granted FROM pg_locks WHERE pid IN (SELECT pid FROM dbe_perf.session WHERE state='active') AND granted = false;"
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event, wait_event_type FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 发现大量会话（超过800个）状态为‘active’，但并未观察到大量未授权的锁（granted=false）。活跃查询本身并不复杂，多为简单的点查和范围查询。锁等待不是主要瓶颈。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞), B3-RC-01 (长事务未及时提交持锁) - 排查发现锁等待数量很少，且没有长事务持有关键锁。

### 排查过程 [T+15m]

排除锁问题后，DBA转向检查系统资源使用情况。通过操作系统命令和数据库内部视图观察CPU和负载。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -b -n 1 | head -20
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND application_name LIKE '%AppServerPool%' LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM dbe_perf.session WHERE application_name LIKE '%AppServerPool%';"
```

**关键发现**: 操作系统显示数据库主进程（gaussdb）的CPU使用率持续在95%以上，系统负载（load average）高达45（远超32核）。进一步查询发现，超过900个活跃连接来自同一个应用标识（AppServerPool），远超该应用平日的连接数（约200）。

**考虑的假设**: C1-RC-02, B1-RC-10
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢) - 此假设与B1-RC-10现象重叠，但需要确认是查询本身并发高，还是连接数异常导致并发高。证据指向连接数异常。

### 根因确认 [T+25m]

DBA联系应用团队确认，得知半小时前进行了应用发布，新的连接池配置参数被错误地设置为‘最大连接数=1000’且‘最小空闲连接数=800’（原配置为200/50）。这导致应用启动后立即向数据库建立了近千个物理连接，且大部分空闲连接也保持活跃。数据库max_connections虽为5000，但短时间内涌入的近千个并发查询请求，严重挤占了CPU资源。每个查询等待CPU调度的开销成为性能瓶颈。

**确认根因**: B1-RC-10
**证据**: 1. dbe_perf.session视图显示来自‘AppServerPool’的连接数激增至900+，与平日基线（~200）严重不符。2. 操作系统监控显示CPU使用率与连接数激增时间点完全吻合，且CPU饱和。3. 应用团队确认了错误的连接池配置。4. 在排除锁、I/O等待等其他因素后，连接数激增是导致CPU饱和和RT升高的直接且唯一可解释的原因。

### 修复措施

紧急回滚应用连接池配置至正确参数，并重启应用服务。同时，在数据库端临时kill部分空闲超时的连接以快速缓解压力。

**修复操作**:

- 协调应用团队回滚配置并重启应用。
- 使用 gsql -d postgres -c "SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE application_name LIKE '%AppServerPool%' AND state='idle' AND state_change < now() - interval '5 min';" 清理部分空闲连接。
- 监控CPU使用率和查询RT，确认在应用重启后逐渐恢复正常。
