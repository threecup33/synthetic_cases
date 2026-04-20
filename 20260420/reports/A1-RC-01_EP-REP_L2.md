# 业务高峰内存激增触发OOM，致主DN异常退出引发复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-01** → **OB-019**: 业务高峰期执行复杂分析查询，并发度高且单个查询消耗大量work_mem进行排序和Hash Join，导致DN进程总内存需求急剧增长，超过操作系统物理内存上限，触发Linux OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer根据其评分算法，选择内存占用最高的GaussDB DN主进程（gaussdb）进行强制终止（kill -9），导致该DN进程异常退出，数据库服务中断。
- **OB-056** → **OB-034**: 主DN进程异常退出后，其上的WAL发送进程（WAL Sender）也随之终止，备库的WAL接收进程（WAL Receiver）无法获取新的WAL日志，导致备库的replay_lsn停滞不前，与主库（原sent_lsn）的差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay_lag）持续升高，已超过5分钟阈值。告警信息显示备库的replay_lsn长时间未更新。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录备库，检查复制状态。发现WAL接收进程存在，但长时间未收到新数据。尝试连接主库失败，提示连接被拒绝。通过集群管理工具检查主节点状态。

**观察到的现象**: OB-056, OB-019

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -h 主库IP -p 26000 -d postgres -c "SELECT 1;"
```

```sql
cm_ctl query -Cvd
```

```sql
ssh 主库节点 "tail -100 /var/log/messages"
```

**关键发现**: 1. 备库查询显示`pg_stat_replication`中无记录，说明WAL发送进程已不存在。2. 直接连接主库端口失败。3. `cm_ctl query`显示主DN状态为`Down`。4. 主库操作系统日志（/var/log/messages）中发现关键条目：`kernel: Out of memory: Killed process 12345 (gaussdb) total-vm:66000MB, anon-rss:58000MB, file-rss:0MB, shmem-rss:0MB`。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-01
**排除的假设**: A1-RC-02：网络分区致多数派DN失联。排除证据：从备库可以ssh到主库节点，网络连通性正常，且CM管理网络心跳未报错。, A1-RC-03：存储介质硬件故障。排除证据：检查主库磁盘SMART信息无异常，且OOM日志先于任何存储I/O错误出现。

### 根因确认 [T+15m]

结合OOM日志，进一步分析主DN在故障前的内存使用情况。通过历史监控数据和数据库日志，定位到触发内存激增的具体负载。

**确认根因**: A1-RC-01
**证据**: 1. 查询`dbe_perf.statement`历史视图，发现在故障时间点前，有多个并发会话执行了包含`ORDER BY`、`DISTINCT`和大表`JOIN`的复杂报表查询。2. 根据`work_mem`配置（64MB）和并发数估算，这些查询可能消耗数GB的会话内存。3. 检查`pg_stat_activity`历史快照（如有）或从应用日志确认，当时并发执行此类查询的会话数超过30个。4. 计算`(work_mem * 并发查询数) + shared_buffers`远超节点物理内存(64GB)，导致系统内存耗尽，触发OOM Killer。

### 修复措施

首先恢复服务，然后优化配置和查询，防止问题复发。

**修复操作**:

- 1. 使用`cm_ctl start`命令重启主DN节点，恢复主备复制。
- 2. 评估后，紧急调整`work_mem`参数至`16MB`，限制单个查询内存消耗。
- 3. 与业务方协调，对触发问题的复杂查询进行优化：增加索引避免排序，改写SQL减少中间结果集。
- 4. 考虑引入连接池或查询队列，限制高峰期的并发复杂查询数量。
- 5. 长期规划，考虑升级节点内存或使用分布式架构分担负载。
