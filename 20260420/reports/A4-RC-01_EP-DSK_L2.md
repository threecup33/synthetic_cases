# CN进程OOM崩溃引发临时文件堆积致磁盘告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_process_memory` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或work_mem配置不当导致内存使用量持续增长，最终超出操作系统物理内存和swap限制，触发Linux内核的OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer根据评分机制选择内存占用最高的进程进行强制终止。在分布式GaussDB中，CN进程（gaussdb）通常是内存消耗大户，因此被选中并发送SIGKILL信号，导致CN进程异常退出。
- **OB-056** → **OB-024**: CN进程异常退出后，其持有的数据库连接和事务上下文丢失，可能导致正在进行的大事务（如批量数据加载、复杂查询）回滚失败或处于未定义状态。在分布式架构下，CN协调DN执行，CN异常可能导致部分DN上的临时文件（如排序、hash溢出文件）未被正常清理，堆积在数据目录的pgsql_tmp/下，快速消耗磁盘空间。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中一个CN节点（cn1）的根分区磁盘使用率在10分钟内从75%飙升至95%，超过90%的告警阈值。告警信息包含磁盘路径 /gaussdb/data/dn1。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录cn1节点，首先检查磁盘空间占用详情，发现pgsql_tmp目录异常巨大。随后检查数据库进程状态，发现CN进程已不存在，且系统日志中存在OOM记录。同时，尝试通过gsql连接该CN失败。

**观察到的现象**: OB-024, OB-019, OB-056

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/dn1/pg_location/pgsql_tmp/*
```

```sql
ps aux | grep gaussdb
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
gsql -h cn1 -p 5432 -d postgres -c 'select 1;'
```

**关键发现**: 1. /gaussdb/data/dn1 目录下 pgsql_tmp 子目录占用超过 50GB 空间。2. 未找到 gaussdb 的 CN 进程。3. /var/log/messages 显示约15分钟前有日志 'Out of memory: Killed process 12345 (gaussdb) total-vm:...'。4. gsql 连接返回 'could not connect to server: Connection refused'。

**考虑的假设**: C3-RC-02, C3-RC-03, A4-RC-01
**排除的假设**: C3-RC-02 (大量临时文件未清理)：临时文件确实是直接原因，但需要探究为何未被清理。, C3-RC-03 (表/索引膨胀致空间持续增长)：检查 pg_database_size 和表大小未发现同期有类似规模的增长，排除。

### 根因确认 [T+20m]

结合系统日志中的OOM记录和CN进程消失的现象，确认根因是CN进程因内存问题被OOM Killer杀死。进一步分析CN节点在崩溃前的监控历史，发现其内存使用率在崩溃前半小时内持续线性增长至接近 max_process_memory 上限。

**确认根因**: A4-RC-01
**证据**: 1. 系统日志明确记录 gaussdb (CN) 进程被 OOM Killer 终止。2. 进程监控历史显示内存使用持续增长至触发OOM。3. CN进程异常退出后，其协调的DN节点上遗留了大量未清理的临时文件（pgsql_tmp），这与分布式查询执行模型相符（CN分配任务，DN生成临时文件）。

### 修复措施

首先清理临时文件释放磁盘空间，然后重启CN进程恢复服务，最后调整内存配置并分析内存增长原因。

**修复操作**:

- 停止 cn1 节点的数据库服务：`cm_ctl stop -n cn1`
- 清理临时文件：`rm -rf /gaussdb/data/dn1/pg_location/pgsql_tmp/*`
- 启动 cn1 节点的数据库服务：`cm_ctl start -n cn1`
- 通过 gsql 连接CN，检查并调低可能过高的 work_mem 或 maintenance_work_mem 会话级设置。
- 分析崩溃前CN上的慢查询日志（pg_log/），定位可能导致内存泄漏的复杂查询或存储过程。
