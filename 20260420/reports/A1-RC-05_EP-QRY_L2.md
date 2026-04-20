# 分布式GaussDB因DN内存泄漏导致进程退出引发查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `256MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-05** → **OB-056**: DN进程因内存泄漏导致其占用的内存持续增长，最终超出操作系统或数据库进程的内存限制，触发OOM Killer或进程内部保护机制，导致进程被强制终止。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳机制检测到该DN节点无响应，经过连续多次心跳超时后，CM将该DN标记为下线状态。
- **OB-040** → **OB-004**: 在分布式架构下，部分数据分片（Shard）的DN下线，导致发往这些分片的查询请求失败或需要重路由到其他可用副本。重路由、重试以及集群状态重新协商的过程，显著增加了查询的整体响应时间。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统触发大量数据库查询超时告警。DBA通过gsql连接到集群，执行简单查询（如`SELECT 1;`）响应缓慢，部分涉及特定业务表的复杂查询完全超时。业务侧反馈多个核心功能页面加载失败或响应时间从毫秒级增长到数十秒。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查集群整体状态和活跃会话。发现部分查询在`dbe_perf.session`视图中长时间处于‘active’状态但无进展。进一步检查集群管理器状态，发现异常。

**观察到的现象**: OB-040, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, node_type, state FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: `cm_ctl query`结果显示，其中一个DN（假设为dn_6002）的状态为‘Down’。`pgxc_node`视图中该节点状态为‘Unknown’。活跃会话中有大量查询在等待来自dn_6002的响应或报错显示连接失败。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-05
**排除的假设**: A1-RC-02 (网络分区)：通过`ping`和`ssh`测试，到dn_6002节点的网络连通性正常，排除网络分区。, A1-RC-03 (存储硬件故障)：登录dn_6002主机，检查磁盘SMART状态和文件系统读写测试（`dd`命令）正常，未发现硬件错误日志。

### 根因确认 [T+25m]

登录到状态为Down的dn_6002节点，检查数据库进程和日志。发现GaussDB主进程已不存在。检查数据库日志（`pg_log/`）和操作系统日志（`/var/log/messages`）。

**确认根因**: A1-RC-05
**证据**: 1. 操作系统日志（`/var/log/messages`）显示，在故障发生前，`gaussdb`进程的RSS内存使用量在数小时内从~10GB持续线性增长至超过30GB。2. 紧接着，日志中出现‘Out of memory: Kill process’记录，PID对应gaussdb进程。3. 数据库的`pg_log`中最后一条日志为进程收到SIGKILL信号后终止，无任何数据文件访问错误或断言失败。4. 使用`gs_ctl start -D /data/dn6002`尝试重启该DN成功，但通过监控观察其内存占用曲线，在无显著负载下仍呈现缓慢增长趋势，印证了内存泄漏的存在。

### 修复措施

1. 短期恢复：在确认其他DN数据完整后，通过CM命令`cm_ctl start -n dn_6002`将已重启的DN重新加入集群，恢复数据分片的完整副本数，查询响应时间逐渐恢复正常。2. 根因修复：收集故障DN的内存上下文（memcontext）统计信息及核心转储（coredump）文件（如果生成），提交给研发团队分析泄漏点。在修复补丁发布前，对该DN设置更激进的重启监控策略。3. 预防措施：调整数据库和操作系统监控，增加对单个数据库进程内存增长趋势的告警，而非仅关注瞬时值。

**修复操作**:

- 分析OS及DB日志确认OOM及内存增长趋势。
- 重启故障DN进程：`gs_ctl start -D /data/dn6002 -M standby` (先以备机启动观察)。
- 通过CM将DN重新上线：`cm_ctl start -n dn_6002`。
- 部署进程内存增长监控告警规则。
- 向研发团队提交故障报告及核心转储文件。
