# 内核Bug导致查询进程Hang住引发响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_active_statements` = `100`
  - `statement_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的复杂查询时，由于一个未修复的bug，导致其进程在执行过程中进入了一个异常状态，无限期地等待一个系统调用（如futex）的返回，进程自身无法感知超时或中断。
- **OB-047** → **OB-005**: 由于进程被卡在内核态的系统调用中，无法继续执行用户态的数据库逻辑，导致该进程正在处理的SQL语句状态持续为‘active’或‘running’，但实际执行进度停滞，无法返回结果。
- **OB-005** → **OB-004**: 大量并发查询中的一部分因进程hang住而长时间无法完成，这些查询的响应时间被拉长至超时阈值以上，导致应用监控到的平均查询响应时间（P99/P999）出现异常升高，触发告警。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统触发告警，显示多个业务模块的数据库查询平均响应时间（P99）从正常的几十毫秒飙升至超过20秒，大量请求超时，用户投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录到CN节点，使用gsql连接数据库，查询当前活动会话。发现部分查询状态为‘active’，但已运行时间远超其正常执行时间，且不消耗CPU。初步怀疑是锁等待或资源争抢。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, now() - query_start AS duration, wait_event_type, wait_event FROM dbe_perf.session WHERE state = 'active' AND now() - query_start > interval '10s' ORDER BY duration DESC;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE pid IN (SELECT pid FROM dbe_perf.session WHERE state = 'active' AND now() - query_start > interval '10s');"
```

**关键发现**: 发现5个会话的查询已运行超过30秒（statement_timeout），状态为‘active’，但wait_event_type和wait_event字段均为空，且未持有任何阻塞性锁。这不符合典型的锁等待场景。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞), B3-RC-01 (长事务未及时提交持锁) - 排除原因：pg_locks视图显示这些hang住的进程并未在等待任何锁资源，且未持有阻塞其他会话的锁。

### 根因确认 [T+25m]

由于排除了锁等待，怀疑是进程自身问题。对其中一个hang住的数据库进程（pid）使用strace进行跟踪，观察其系统调用状态。

**确认根因**: A6-RC-03
**证据**: 执行命令 `strace -p <hang_pid>` 后，输出反复显示进程卡在 `futex(0x7f8babc0b9d0, FUTEX_WAIT, 0, NULL)` 系统调用上，没有任何进展。强制终止（kill -9）该进程后，其处理的查询立即失败。检查操作系统日志（/var/log/messages）和数据库日志（pg_log/），均无OOM、I/O错误或panic记录。结合该查询模式（涉及特定JSONB函数嵌套）在近期版本升级后才出现，确认为数据库内核在处理该特定路径时触发了bug，导致进程在内核态无限等待。

### 修复措施

1. 临时规避：识别并终止所有因同一原因hang住的数据库进程。2. 长期修复：收集strace日志、core dump（如果生成）及触发查询的SQL文本，提交给华为技术支持团队。在官方修复补丁发布前，在应用侧暂时规避触发该bug的特定查询写法。

**修复操作**:

- SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE state = 'active' AND now() - query_start > interval '30s' AND wait_event_type IS NULL;
- 与应用开发团队沟通，临时修改业务逻辑，避免使用 `jsonb_function_a(jsonb_function_b(...))` 的深层嵌套写法。
- 向华为技术支持提交工单，附上故障详情、GaussDB版本、strace输出及触发SQL。
