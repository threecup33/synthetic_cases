# 高并发场景下线程池配置不足与CPU争抢共同导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `50`
  - `max_connections` = `1000`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_size）配置过低，无法容纳突增的并发连接，导致活跃线程数迅速达到上限。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新到达的查询请求无法立即获得线程资源，只能进入等待队列，导致线程池队列积压。
- **OB-014** → **OB-005**: 查询请求在队列中长时间等待，无法开始执行，从应用视角看，语句状态为‘running’但实际无进展。
- **OB-005** → **OB-004**: 查询在队列中等待的时间计入总响应时间，导致应用端感知的查询响应时间异常升高。
- **C1-RC-02** → **OB-016**: 大量并发短查询（如点查）同时执行，每个查询都需要解析、优化、执行，导致CPU密集型操作集中，CPU使用率持续高位。
- **OB-016** → **OB-017**: CPU持续高利用率导致运行队列中的进程数增加，系统负载平均值（load average）随之升高并超过物理CPU核数。
- **OB-017** → **OB-012**: 高系统负载导致进程调度延迟增加，持有锁的事务可能因CPU调度不及时而延迟释放锁，其他等待该锁的事务等待时间变长，超过lock_timeout。
- **OB-012** → **OB-004**: 查询因等待锁超时而失败或重试，以及锁等待本身消耗的时间，都直接导致了查询响应时间的异常升高。

## 误导假设

### 假设 1: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-005, OB-014
- 排除证据: 通过查询 `dbe_perf.session_history` 或 `pg_stat_activity`，发现长时间运行的会话（state='active'）其当前正在执行的SQL并非复杂查询，且 `pg_stat_statements` 视图显示这些SQL的历史平均执行时间均在毫秒级，不符合‘慢查询’特征。队列积压主要由大量短时查询堆积导致。

### 假设 2: B4-RC-03 — 长事务持有线程不释放

- 支持该假设的 OB: OB-012, OB-005
- 排除证据: 检查 `pg_stat_activity` 视图，设置 `state_change` 条件过滤长时间空闲事务。发现虽然存在锁等待（OB-012），但持有锁的事务本身执行时间并不长，且 `backend_xid` 和 `backend_xmin` 显示没有长时间未提交的事务。锁等待主要由高负载下的调度延迟引起，而非长事务持锁不释放。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易服务的数据库查询平均响应时间从平时的50ms飙升至5秒以上，大量请求超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，使用gsql连接数据库，检查当前活动会话和系统负载。

**观察到的现象**: OB-015, OB-014, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = current_node();"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 发现 `pg_stat_activity` 中大量会话状态为‘active’，且 `dbe_perf.thread_wait_status` 显示线程池活跃线程数已达50（与配置一致），队列中有大量等待线程。操作系统层面，CPU使用率高达95%，load average为12（机器为8核）。

**考虑的假设**: B4-RC-02, B4-RC-03
**排除的假设**: B4-RC-02 — 未发现典型慢查询证据, B4-RC-03 — 未发现长事务证据

### 根因确认 [T+20m]

进一步分析，DBA确认了线程池瓶颈和CPU资源争抢是两个相互加剧的独立根因。

**确认根因**: B4-RC-01, C1-RC-02
**证据**: 1. 线程池配置证据：`gs_guc reload -Z coordinator -N all -I all -c 'thread_pool_size=50'` 确认配置值。结合业务高峰期的并发连接数（通过 `pg_stat_activity` 估算约300+），50个线程严重不足。2. CPU争抢证据：`pg_stat_statements` 显示TOP SQL均为简单SELECT，但调用频率极高。`vmstat 1` 显示CPU的us和sy占比都很高，符合短查询密集型特征。两个根因共同作用：线程池队列（OB-014）导致查询延迟，高CPU负载（OB-016/017）又加剧了锁释放和查询执行的延迟，最终汇聚成响应时间飙升（OB-004）。

### 修复措施

采取临时扩容与配置优化相结合的修复措施。

**修复操作**:

- 临时方案：在业务低峰期，使用 `gs_guc reload` 命令动态调整 `thread_pool_size` 从50增加到150，并适度调整 `lock_timeout` 避免大量超时。
- 根本优化：与业务侧协调，优化应用连接池配置，避免瞬时过高并发冲击。同时，评估硬件资源，考虑为CN节点增加CPU核心或进行读写分离，分散查询压力。
- 监控加固：增加对 `dbe_perf.thread_pool_status` 和系统负载的监控告警，提前发现资源瓶颈。
