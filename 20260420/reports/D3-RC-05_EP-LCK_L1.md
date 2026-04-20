# 因 lock_timeout 设置过短触发死锁日志告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1s`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-05** → **OB-012**: 数据库配置了过短的 `lock_timeout`（例如 1 秒），当事务 A 因等待事务 B 持有的锁而阻塞时，若等待时间超过 `lock_timeout`，事务 A 将被强制取消并回滚。
- **OB-012** → **OB-011**: 当事务 A 因 `lock_timeout` 被取消回滚时，它会释放其持有的所有锁。如果此时事务 C 正在等待事务 A 持有的锁，而事务 A 又正在等待事务 C 持有的锁（或事务 C 等待的锁），这种因一方回滚而突然释放锁的场景，可能暴露或触发一个原本隐藏的循环等待条件，导致数据库死锁检测机制记录下死锁信息。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库主节点出现死锁日志。应用日志也反馈部分交易出现‘deadlock detected’错误，导致业务失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA 登录主库，首先检查当前锁等待和死锁历史。发现死锁频率异常高，且涉及的表都是核心交易表。初步怀疑是应用逻辑或长事务导致的锁竞争。

**观察到的现象**: OB-011, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event like '%lock%' AND state='active';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE query LIKE '%UPDATE your_core_table%' AND state='active';"
```

```sql
gsql -d postgres -c "SELECT pg_read_file('pg_log/postgresql-$(date +%Y-%m-%d)_*.log') WHERE message LIKE '%deadlock%' LIMIT 5;"
```

**关键发现**: 1. `wait_events` 视图显示有多个会话在等待 `RowLock`。2. 死锁日志详细显示，死锁涉及两个或三个会话，但其中一个会话的最终状态是 `canceling statement due to lock timeout`，然后死锁被检测到。3. 检查 `pg_stat_activity`，发现大量被 `lock_timeout` 取消的会话。

**考虑的假设**: B3-RC-01, B3-RC-03, D3-RC-05
**排除的假设**: B3-RC-01 (长事务未及时提交持锁)：检查活跃事务的 `xact_start` 时间，未发现异常长的事务。, B3-RC-03 (锁获取顺序不一致致死锁)：分析死锁日志中的锁等待链，发现其中一个事务因超时回滚，打乱了常规的死锁形成模式，非纯粹的应用逻辑顺序问题。

### 根因确认 [T+20m]

聚焦于死锁日志中频繁出现的 `lock timeout` 提示。检查数据库相关超时参数配置。

**确认根因**: D3-RC-05
**证据**: 执行 `gsql -d postgres -c 'SHOW lock_timeout;'`，结果显示 `lock_timeout` 被设置为 `1s`。结合死锁日志分析，在高并发更新场景下，1秒的锁等待时间极易被触发。当事务A等待事务B的锁超过1秒后，事务A被强制取消回滚。在其回滚释放锁的瞬间，如果事务C正在等待事务A持有的锁，而事务A（在回滚前）又在等待事务C（或事务C等待链上的事务）持有的锁，这个瞬间的状态变化被死锁检测器（`deadlock_timeout` 默认为1秒）捕捉，从而记录为死锁。根本原因是 `lock_timeout` 资源限制设置过短，加剧了锁竞争表象并触发了死锁检测日志。

### 修复措施

根据业务可接受的锁等待时间，调整 `lock_timeout` 参数，并观察死锁告警频率。

**修复操作**:

- 1. 与业务侧评估，将 `lock_timeout` 从 `1s` 调整为 `10s`：`gsql -d postgres -c \"ALTER SYSTEM SET lock_timeout TO '10s';\"`
- 2. 重载配置：`gsql -d postgres -c \"SELECT pg_reload_conf();\"`
- 3. 持续监控死锁日志和业务失败率，确认告警消失。
