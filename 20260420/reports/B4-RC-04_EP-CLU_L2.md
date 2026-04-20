# 业务高峰连接数超限致线程池队列积压，引发集群不可用告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `5000`
  - `thread_pool_attr` = `'100, 10'`
  - `connect_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-04** → **OB-014**: 应用层配置的连接池最大连接数（如 1000）远大于数据库线程池的 max_thread_num（如 100）。当业务高峰并发连接请求超过线程池容量时，新连接无法立即分配到工作线程，只能在队列中等待，形成积压。
- **OB-014** → **OB-042**: 线程池队列持续积压，导致连接请求的处理延迟急剧增加。当队列满或等待时间超过数据库连接超时参数（如 connect_timeout）时，数据库服务端开始拒绝新的连接请求，返回连接失败错误。
- **OB-042** → **OB-041**: 集群管理组件（CM）通过健康检查探测数据库服务端口，发现主DN（Primary）持续拒绝所有新连接（包括CM自身的探测连接），CM判定该DN服务不可用。根据集群仲裁规则，当主DN被判定不可用且无健康备DN可接管时，CM将集群状态标记为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。DBA登录集群管理节点，使用 cm_ctl 查询集群状态确认告警。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查各节点进程状态和网络连通性，排除硬件和网络故障。然后登录主DN节点，尝试使用gsql连接数据库，发现连接被拒绝。检查数据库日志（pg_log/）和系统资源。

**观察到的现象**: OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h 127.0.0.1 -p 26000 -d postgres -U omm -W '********' -c '\q'
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log
```

```sql
top -b -n 1 | head -20
```

```sql
netstat -anp | grep 26000
```

**关键发现**: 1. cm_ctl 显示集群状态为“Unavailable”，主DN状态为“Down”。2. gsql连接失败，报错“FATAL: sorry, too many clients already”。3. 数据库日志中大量“could not accept new connection: Resource temporarily unavailable”及“thread pool queue is full”信息。4. CPU和内存使用率正常，无OOM迹象。5. 网络端口26000处于LISTEN状态。

**考虑的假设**: A4-RC-01, A1-RC-05, B4-RC-04
**排除的假设**: A4-RC-01: CN进程OOM崩溃。证据：主DN进程存在且内存使用稳定，无崩溃core文件。, A1-RC-05: DN进程内存泄漏累积。证据：通过top和gs_ssh查看，DN进程内存（RES）稳定，无持续增长趋势。

### 根因确认 [T+15m]

聚焦于连接数问题。查询当前连接数、线程池状态，并与应用配置的数据库连接池参数进行比对。

**确认根因**: B4-RC-04
**证据**: 1. 查询线程池状态：`SELECT * FROM dbe_perf.threadpool_status;` 显示 `waiting_task_cnt`（等待任务数）持续为高值（如500+），`total_thread_num` 达到配置上限100。2. 查询当前连接数：`SELECT count(*) FROM pg_stat_activity WHERE state != 'idle';` 结果约为100（活跃线程数上限）。3. 与应用团队确认，其应用服务器连接池配置的最大连接数为1000，远高于数据库线程池的100个工作线程。业务高峰时，并发请求瞬间涌入，导致线程池队列迅速积压并满队列，后续所有连接请求被拒绝。

### 修复措施

临时扩容线程池以恢复服务，长期需协调应用与数据库配置。

**修复操作**:

- 1. 紧急调整主DN线程池参数：`gs_guc reload -Z datanode -N all -I all -c 'thread_pool_attr=\'200,20\''`。
- 2. 重启主DN服务使参数生效：`gs_ctl restart -Z datanode -D /gaussdb/data/db1`。
- 3. 服务恢复后，与应用架构师协调，将应用端数据库连接池最大连接数下调至与数据库线程池容量匹配的范围（如150），并引入连接等待超时和熔断机制。
- 4. 建立数据库连接数监控告警，对 `dbe_perf.threadpool_status.waiting_task_cnt` 设置阈值。
