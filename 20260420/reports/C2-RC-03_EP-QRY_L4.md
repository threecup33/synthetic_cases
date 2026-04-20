# 长连接内存泄漏与慢查询积压共同导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `thread_pool_size` = `256`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-03** → **OB-020**: 应用连接池中的长连接因内存泄漏导致进程RSS持续增长，物理内存耗尽后系统开始使用swap空间，swap使用率持续上升。
- **OB-020** → **OB-019**: swap空间被大量使用后，系统内存压力巨大，内核OOM Killer被触发，开始选择并杀死占用内存大的进程以释放内存。
- **OB-019** → **OB-028**: OOM Killer杀死的进程可能包括数据库后台进程或文件系统缓存进程，导致I/O路径暂时中断或抖动；同时，大量内存页被换出到swap，后续访问这些数据需要从慢速的swap设备读取，导致磁盘I/O等待队列增长，await指标持续升高。
- **OB-028** → **OB-031**: 磁盘I/O等待队列过长，导致每个I/O请求的响应时间（延迟）显著增加，表现为存储读写延迟突增。
- **OB-031** → **OB-004**: 查询执行过程中需要读取数据页，存储读写延迟的突增直接导致查询的I/O等待时间变长，整体响应时间异常升高。
- **B4-RC-02** → **OB-014**: 大量复杂报表查询（慢查询）执行时间过长，长时间占用线程池中的工作线程。
- **OB-014** → **OB-005**: 线程池中的工作线程被慢查询占满，新的查询请求进入队列等待，在队列中长时间处于‘running’状态但实际并未获得执行资源，无进展。
- **OB-005** → **OB-004**: 大量查询在队列中长时间等待执行，从客户端视角看，查询从发起到收到响应的总时间（响应时间）异常升高。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示值为 '16GB'。服务器总内存为 256GB，shared_buffers 占比仅为 6.25%，远未达到挤占 OS cache 的程度。同时，检查 `/proc/meminfo` 发现 `Cached` 字段值仍然很大，表明 OS page cache 并未被严重挤占。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-020
- 排除证据: 检查数据库配置 `SHOW work_mem;` 显示为 '64MB'，属于合理范围。同时，查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，未发现大量会话同时使用接近 work_mem 上限的内存进行排序或哈希操作。内存压力的来源并非并发的大 work_mem 操作。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间（P99）从平时的200ms左右飙升至10秒以上，部分前端页面超时。监控大盘显示数据库集群整体查询延迟指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先登录到集群的一个CN节点，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
top -b -n 1 | head -20
```

```sql
vmstat 2 5
```

```sql
iostat -x 2 5
```

**关键发现**: 1. `session_stat` 显示大量会话处于 'active' 状态。2. `top` 命令显示 GaussDB 进程 RSS 内存使用总量异常高，接近物理内存上限。3. `vmstat` 显示 `si` (swap in) 和 `so` (swap out) 持续非零，`free` 内存极少。4. `iostat` 显示数据盘 `await` 指标持续在 100ms 以上，远高于正常值（<10ms）。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-03, B4-RC-02
**排除的假设**: C2-RC-01 (通过检查 shared_buffers 配置和 OS cache 状态排除), C2-RC-02 (通过检查 work_mem 配置和会话内存详情排除)

### 根因确认 [T+45m]

在排除了配置问题后，DBA深入分析内存使用细节和线程池状态。怀疑点聚焦在长连接内存泄漏和慢查询积压。

**确认根因**: C2-RC-03, B4-RC-02
**证据**: 1. 执行 `ps aux | grep gaussdb | grep -v grep` 并计算总 RSS，发现远超 (shared_buffers + 预期work_mem消耗)。2. 编写脚本定期（每分钟）通过 `gsql` 查询 `dbe_perf.session_memory` 中每个后台进程的 `used_memory`，并关联 `pg_stat_activity` 的 `backend_start`。发现一批启动时间超过24小时的应用连接，其 `used_memory` 在持续缓慢增长，而业务逻辑显示这些连接应处于空闲状态。这是典型的内存泄漏迹象。3. 同时，检查 `dbe_perf.thread_wait_status` 发现大量线程状态为 `thread pool wait`，且 `dbe_perf.local_threadpool_status` 显示 `waiting_task_cnt` 队列积压数百。关联 `session_stat` 发现队列中的查询多为几个特定的复杂报表SQL，执行计划显示涉及大表关联和排序。

### 修复措施

采取短期缓解和长期根治措施。

**修复操作**:

- 短期：1. 与业务方协调，分批重启应用服务，释放有内存泄漏的长连接。使用 `cm_ctl` 命令安全重启受影响CN节点的GaussDB进程，彻底释放泄漏的内存。2. 对识别出的复杂报表SQL，临时在业务低峰期通过 `gsql` 执行 `SET statement_timeout = '30s'` 后运行，避免其长时间占用线程。
- 长期：1. 反馈给应用开发团队，修复连接池或应用逻辑中导致内存泄漏的代码。2. 为问题报表SQL创建合适的索引或优化其查询逻辑。3. 考虑调整 `thread_pool_size` 或引入查询队列管理。4. 部署更细粒度的会话内存监控，设置告警阈值。
