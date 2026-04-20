# GaussDB DN进程内存泄漏触发OOM Killer导致实例重启

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_process_memory` = `80GB`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-04** → **OB-020**: GaussDB DN进程因内存泄漏或内存上下文管理异常，导致其RSS（常驻内存）持续线性增长，物理内存被耗尽后，操作系统开始将不活跃的内存页交换（swap）到磁盘，以腾出物理内存空间，表现为swap使用率持续上升。
- **OB-020** → **OB-019**: 随着进程内存持续增长，swap空间也被快速耗尽，系统物理内存和swap空间均接近枯竭。当系统检测到内存严重不足时，内核的OOM Killer被触发，根据评分机制选择并强制终止占用内存最多的进程（通常是泄漏的GaussDB DN进程），以释放内存，防止系统完全僵死。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示集群中一个DN节点（dn_6002）的数据库进程消失，服务端口无法连接。同时，操作系统日志（/var/log/messages）中出现'OOM Killer'相关记录，显示一个名为'gaussdb'的进程因内存不足被终止。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录故障节点，首先检查数据库日志（/gaussdb/data/dn_6002/pg_log/），发现日志在OOM时间点附近中断，无正常关闭记录。检查操作系统资源历史监控，发现故障前该节点内存使用率持续数小时线性增长至接近100%，swap使用率也从0%同步增长至80%以上。

**观察到的现象**: OB-020, OB-019

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages | tail -5
```

```sql
free -h
```

```sql
sar -r 1 10
```

```sql
gs_ctl status -D /gaussdb/data/dn_6002
```

**关键发现**: 1. 系统日志确认gaussdb进程被OOM Killer终止。2. 当前swap使用率仍高达75%，表明内存压力巨大。3. 数据库实例处于停止状态。4. 历史监控图表显示内存和swap使用率在数小时内呈稳定斜坡式上升，而非突发尖峰。

**考虑的假设**: C2-RC-02, C2-RC-05, C2-RC-04
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗): 检查pg_stat_activity历史快照和当前参数，work_mem设置为64MB，且故障时段并无异常高并发的复杂排序或哈希操作。内存增长曲线平滑，不符合并发任务突发性消耗特征。, C2-RC-05 (大量并发hash join同时持有内存): 查询dbe_perf.statement_history，故障前时段未发现大量消耗巨大work_mem的hash join查询。内存泄漏的进程在业务低峰期仍在持续增长，与查询负载无关。

### 根因确认 [T+25m]

重启故障DN实例后，DBA开始精细化监控。使用操作系统工具跟踪特定gaussdb进程的内存变化，同时查询GaussDB内部内存上下文视图，定位泄漏点。

**确认根因**: C2-RC-04
**证据**: 1. 使用命令 `ps -p <new_gaussdb_pid> -o rss,sz,cmd` 和 `top -p <new_gaussdb_pid>` 定期观察，发现该DN进程的RSS（Resident Set Size）在以约50MB/分钟的稳定速率增长，即使在没有业务请求的空闲时段也是如此，这明确指向进程自身的内存泄漏，而非业务负载导致。2. 连接数据库后，查询 `SELECT * FROM dbe_perf.memory_node_detail;` 和 `SELECT * FROM pg_stat_get_mem_mctx_reserved();`，发现名为 'CacheMemoryContext' 的一个子上下文内存预留量异常高且只增不减，与进程RSS增长趋势吻合。结合知识库，该现象与某个已知的特定版本GaussDB在特定场景下缓存管理上下文存在内存释放缺陷的Bug描述一致。

### 修复措施

确认根因为软件缺陷导致的内存泄漏后，采取临时规避和根本解决措施。

**修复操作**:

- 临时措施：在运维窗口期，对该DN执行有计划的重启，以释放累积的泄漏内存。并调整监控，对DN进程的RSS增长速率设置告警。
- 根本解决：从华为技术支持处获取针对该内存泄漏Bug的补丁包，在测试环境验证后，滚动升级集群至修复后的版本。
