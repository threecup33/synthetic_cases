# DN内存配置超限触发OOM，导致集群查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `64GB`
  - `work_mem` = `1GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-06** → **OB-019**: shared_buffers和work_mem配置总和远超物理内存，导致数据库进程启动后，其静态分配的内存加上动态增长的工作内存迅速耗尽系统可用内存，触发操作系统的OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer为了释放内存，选择并强制终止（kill）了占用内存最大的GaussDB DN主进程，导致该DN进程异常退出。
- **OB-056** → **OB-004**: 在分布式集群中，一个DN进程异常退出，导致该数据分片不可用。发往该分片的查询要么失败，要么需要等待集群管理器（CM）触发故障切换（备DN接管），在此期间查询会长时间等待或无响应，从应用视角看表现为查询响应时间异常升高或超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，显示核心交易接口平均响应时间从毫秒级飙升至数十秒，大量请求超时。DBA收到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接CN，检查当前活动会话和集群状态。发现部分查询长时间处于‘running’状态。使用cm_ctl查询集群状态，发现一个DN（假设为dn_6001）状态异常。

**观察到的现象**: OB-005, OB-056

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, state FROM pgxc_node;"
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, state, query, now() - xact_start AS duration FROM dbe_perf.session WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: cm_ctl显示dn_6001状态为‘Down’。pgxc_node视图中该DN状态为‘d’。活动会话中，涉及该DN所在分片表的查询状态为‘active’但长时间无进展。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-06
**排除的假设**: A1-RC-02: 检查同一物理节点上的其他进程及网络连通性（ping, ssh），网络无异常。A1-RC-03: 登录dn_6001所在主机，检查磁盘SMART状态及dmesg日志，未发现硬件I/O错误报告。

### 根因确认 [T+20m]

登录到dn_6001所在服务器，检查操作系统日志（/var/log/messages）。发现关键日志条目显示GaussDB进程被OOM Killer终止。随后检查该服务器的内存配置和GaussDB内存参数。

**确认根因**: A1-RC-06
**证据**: 1. /var/log/messages显示：'Out of memory: Killed process 12345 (gaussdb)...'。2. 服务器物理内存为64GB。3. 检查DN数据目录下的postgresql.conf，发现配置了shared_buffers = 64GB, work_mem = 1GB。仅这两项静态配置已试图占用远超物理内存的空间（未考虑OS和其他进程开销），导致进程启动后不久即因内存耗尽被OOM Killer杀死。

### 修复措施

调整DN内存参数至合理范围，重启DN进程，并监控集群恢复情况。

**修复操作**:

- 在dn_6001的postgresql.conf中，将shared_buffers修改为16GB（约为物理内存的1/4），work_mem修改为64MB。
- 使用cm_ctl启动该DN：`cm_ctl start -n dn_6001`。
- 监控cm_ctl状态和业务查询响应时间，确认DN恢复正常，查询性能恢复。
- 制定巡检项，检查所有DN节点的内存参数配置是否超过物理内存的70%。
