# 分布式集群因DN内存突增崩溃导致查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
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
  - `max_process_memory` = `32GB`
  - `work_mem` = `64MB`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-01** → **OB-056**: DN进程因处理复杂查询（如大表Hash Join）导致work_mem等动态内存需求激增，超出操作系统或数据库进程内存限制，触发OOM Killer或进程自身内存保护机制，导致进程被强制终止。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理组件CM（Cluster Manager）通过心跳检测机制发现该DN节点无响应，连续多次心跳超时后，CM将其标记为下线状态，并更新集群状态。
- **OB-040** → **OB-004**: 在分布式架构下，一个DN下线导致数据分片不可用，所有涉及该分片的查询（无论是直接路由还是分布式事务）均会失败或长时间等待重试，从应用视角看表现为查询超时和响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个业务模块的数据库查询响应时间从毫秒级飙升至数十秒，大量接口超时，用户投诉系统卡顿。通过监控大盘初步观察，整体QPS下降，平均响应时间曲线出现陡升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录集群，尝试通过CN节点执行简单查询并检查集群状态。发现部分涉及特定业务表的查询卡住，而简单系统查询正常。随即检查集群整体状态。

**观察到的现象**: OB-040, OB-043

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT nodename, nodeport, state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event, wait_event_type FROM dbe_perf.session_statistics WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

**关键发现**: 1. `pgxc_node` 显示其中一个DN（dn_6002）状态为 'unknown'。2. `cm_ctl query` 显示集群状态为 'Degraded'，并明确提示 dn_6002 节点异常。3. 活跃会话中堆积了大量等待 `Distribute Plan` 或 `Remote Query` 的语句。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-01
**排除的假设**: A1-RC-02 (网络分区)：通过 `ping` 和 `ssh` 测试，到故障DN节点的网络连通性正常，排除网络分区。, A1-RC-03 (存储硬件故障)：登录故障DN主机，检查 `dmesg` 和 `/var/log/messages`，未发现磁盘SMART告警或IO错误日志，初步排除存储硬件故障。

### 根因确认 [T+20m]

登录故障DN（dn_6002）所在主机，检查数据库日志和系统资源历史记录。

**确认根因**: A1-RC-01
**证据**: 1. 查看数据库日志 `cd /gaussdb/data/dn_6002/pg_log && tail -100 postgresql-*.log`，发现关键日志：`FATAL:  terminating process 12345 due to memory overflow` 和 `WARNING:  server process (PID 12345) was terminated by signal 9: Killed`。2. 检查系统日志 `journalctl --since '10 minutes ago' | grep -i oom`，确认在故障时间点附近，内核OOM Killer因系统内存耗尽杀死了GaussDB的DN进程。3. 进一步分析故障前该DN的监控，发现其内存使用率在几分钟内从40%急速攀升至95%以上，与一个刚上线的新报表批量查询任务时间点吻合。该任务涉及大表关联，执行计划显示使用了Hash Join。

### 修复措施

1. 紧急措施：通过CM尝试重启故障DN：`cm_ctl restart -n dn_6002`。重启后DN恢复，集群状态自动恢复为 'Normal'，应用查询逐渐恢复正常。2. 根本解决：与开发团队 review 问题查询，优化SQL，增加过滤条件减少中间结果集。同时，临时调整该业务会话的 `work_mem` 设置（通过 `SET work_mem='256MB';`），并规划对数据库参数 `max_process_memory` 进行整体评估和优化。

**修复操作**:

- 使用 cm_ctl 重启故障DN节点
- 优化问题SQL语句
- 临时调整特定会话的work_mem参数
