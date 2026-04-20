# 主DN进程因存储I/O无响应而Hang，引发线程池积压与CPU使用率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `500`
  - `thread_pool_workers` = `32`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-04** → **OB-047**: 主DN进程在执行一个需要大量I/O的查询时，因底层存储I/O响应缓慢且进程内部无超时机制，导致进程在read/write等系统调用上无限期等待，进程状态表现为D (uninterruptible sleep)。
- **OB-047** → **OB-014**: 主DN的worker线程因卡在I/O系统调用而无法释放，导致线程池中的可用线程被逐渐耗尽。新的客户端连接请求无法获取到工作线程进行处理，只能在队列中等待，形成积压。
- **OB-014** → **OB-016**: 大量积压的查询请求在队列中等待，当有工作线程释放后，这些请求被快速调度执行。由于积压的请求多为计算密集型查询（如复杂聚合、排序），短时间内大量并发执行导致CPU资源被迅速抢占，使用率持续飙高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主机CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，发现部分查询响应极慢，但数据库服务整体可连接。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

登录主机，使用top命令确认是数据库进程gaussdb占用了大量CPU。通过gsql连接数据库，查询dbe_perf.session_stat视图，发现大量会话状态为‘active’，但执行时间很长。进一步检查线程池状态。

**观察到的现象**: OB-018, OB-014

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, state, query_start, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%';"
```

```sql
gsql -d postgres -c "SELECT count(*) as waiting_count FROM dbe_perf.thread_wait_status WHERE wait_status='wait cmd';"
```

**关键发现**: 1. gaussdb进程CPU占用率高。2. 有超过20个活跃查询，部分已运行数十分钟。3. 线程池worker线程（共32个）几乎全部处于‘active’状态。4. 发现有大量会话在等待‘wait cmd’，表明线程池队列存在积压。

**考虑的假设**: C1-RC-01, B4-RC-02
**排除的假设**: C1-RC-01 (大量并发全表扫描): 检查活跃查询的执行计划，并非全是全表扫描，且历史负载并未突增，排除。, B4-RC-02 (大量慢查询长期占用线程): 确实是慢查询，但需要探究线程为何‘慢’且不释放。检查锁等待和I/O等待。

### 根因确认 [T+25m]

怀疑有进程Hang住导致线程无法释放。使用strace跟踪几个运行时间最长的gaussdb线程。同时检查操作系统I/O状态。

**确认根因**: A6-RC-04
**证据**: 1. 执行 `strace -p <pid_of_slow_worker>` 跟踪一个活跃的worker线程，发现其反复卡在 `pread64` 系统调用上，长时间无返回。2. 使用 `iostat -x 1` 查看磁盘，发现对应数据盘的 `await` 指标异常高（>1000ms），但 `%util` 并不高，表明存储子系统响应极端缓慢，可能是后端存储网络或硬件问题。3. 检查数据库日志(pg_log)，未发现明显的I/O错误报告。综合判断：数据库进程因底层存储I/O无响应而卡在系统调用，且进程内部无I/O超时机制，导致线程永久挂起。

### 修复措施

由于是底层存储问题，优先联系存储团队排查硬件或网络。为临时恢复服务，在确认主备同步正常后，执行主备切换，将业务流量切至备库。

**修复操作**:

- 联系存储团队检查存储阵列和光纤网络状态。
- 使用 cm_ctl 执行主备切换: `cm_ctl switchover -n <standby_node_name> -D <standby_data_dir>`。
- 切换后，原主库（现备库）重启以释放所有挂起的进程：`gs_ctl restart -D <original_primary_data_dir>`。
- 修复存储问题后，将集群恢复为原始主备关系。
