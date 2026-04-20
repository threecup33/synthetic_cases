# 主DN进程内存泄漏累积导致进程退出引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-05** → **OB-056**: DN进程因内存泄漏导致其占用的内存持续增长，最终超出操作系统或数据库进程的内存限制，触发OOM Killer或进程内部保护机制，导致进程被强制终止。
- **OB-056** → **OB-004**: 主DN进程异常退出后，集群管理组件（CM）会触发主备切换。在切换期间，新的主DN需要完成回放WAL、重建连接等操作，导致集群短暂不可用或服务降级，所有查询请求的响应时间因此异常升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，核心业务应用的数据库查询平均响应时间从正常的10ms内飙升至5秒以上，大量应用请求超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录数据库，首先检查当前活动会话和集群状态。

**观察到的现象**: OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_instance_time;"
```

**关键发现**: 1. `pg_stat_activity`显示大量查询状态为‘active’，但执行时间很短，不像是慢查询堆积。2. `cm_ctl query`显示集群状态为‘Normal’，但主DN（node1）的进程ID在约2分钟前发生过变化。3. `dbe_perf.global_instance_time`显示在告警时间点附近，数据库实例时间有短暂停滞。这提示可能发生了主DN重启。

**考虑的假设**: B1-RC-01, B1-RC-02, A1-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查相关慢查询的执行计划，发现索引使用正常，排除。, B1-RC-02 (统计信息滞后)：对核心表执行`ANALYZE`后，查询性能未改善，排除。, A1-RC-01 (DN工作负载内存突增)：检查告警前监控，未发现业务量或单查询内存使用的突增，排除。

### 根因确认 [T+25m]

怀疑主DN发生了异常重启。检查主DN的日志以确定重启原因。

**确认根因**: A1-RC-05
**证据**: 查看主DN的pg_log日志（`/gaussdb/data/db1/pg_log/postgresql-2024-xx-xx_xxxxxx.log`），在告警时间点前发现关键日志条目：1. 多条关于后台进程（如autovacuum worker, WAL writer）申请大块内存（>1GB）的WARNING日志。2. 进程内存使用监控显示，`gaussdb`进程的RSS内存在过去24小时内从约12GB缓慢增长至接近30GB（接近配置的`max_process_memory`上限）。3. 最终有一条日志：`FATAL:  terminating process due to memory exhaustion`，紧接着是进程退出的日志。这表明DN进程因内存耗尽被终止，而非配置的静态内存超限（A1-RC-06），也非单次查询突增（A1-RC-01），符合内存泄漏累积的特征。结合进程退出（OB-056）导致主备切换，引发了查询响应时间升高（OB-004）。

### 修复措施

1. 短期：重启发生内存泄漏的DN节点，恢复服务。2. 中期：分析内存泄漏的具体模块，通过调整相关参数（如`autovacuum_max_workers`, `maintenance_work_mem`）或应用补丁来缓解。3. 长期：升级数据库版本至修复了相关内存泄漏问题的版本，并加强进程内存使用的监控告警。

**修复操作**:

- 使用`cm_ctl switchover`手动执行一次主备切换，将业务切至健康的备机。
- 在原主DN节点上，使用`gs_ctl restart -D /gaussdb/data/db1`重启数据库进程。
- 部署更细粒度的内存监控，跟踪`gaussdb`进程RSS和PSS内存变化趋势。
- 向社区提交日志并关注相关内存泄漏问题的修复进展。
