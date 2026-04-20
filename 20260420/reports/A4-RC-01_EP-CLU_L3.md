# 分布式GaussDB集群因CN节点OOM崩溃导致应用侧服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `256MB`
  - `thread_pool_attr` = `'16, 256'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或并发大查询消耗内存超过节点物理内存上限，触发Linux内核OOM Killer机制，强制终止进程以释放内存。
- **OB-019** → **OB-056**: OOM Killer强制终止了CN进程，导致CN节点上的数据库服务进程异常退出，进程状态变为终止。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现CN进程已退出，无法响应心跳，因此CM将该CN节点标记为下线状态。
- **OB-040** → **OB-043**: 在分布式架构中，一个CN节点下线，集群仍能通过其他CN节点提供服务，但整体服务能力下降，集群状态进入降级运行模式。
- **OB-043** → **OB-041**: 由于业务应用配置了特定的连接串，只连接了该故障CN节点。当该CN节点下线后，应用无法连接到任何可用的CN节点，导致从应用视角看，整个集群服务不可用，触发集群不可用告警。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA登录故障CN节点所在服务器，使用`df -h`命令检查磁盘使用率，发现数据盘和WAL盘使用率均未超过80%（OB-024未完全成立）。进一步检查`pg_xlog`（或`pg_wal`）目录大小，其增长在正常范围内（OB-025不成立）。同时，查询`pg_log`中的数据库日志，未发现‘could not write to WAL file’或‘disk full’等与磁盘空间相关的错误。因此排除磁盘满导致进程崩溃的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发‘集群不可用’告警（EP-CLU）。应用团队反馈所有业务连接失败，错误信息为‘Connection refused’。通过集群管理界面查看，集群状态显示为‘不可用’（OB-041）。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查整体状态。发现集群处于‘降级运行’状态（OB-043）。进一步查看节点详情，发现一个CN节点（cn1）的状态为‘Down’，CM已将其标记为下线（OB-040）。同时，其他CN和DN节点状态正常。初步怀疑是单个CN节点故障。

**观察到的现象**: OB-043, OB-040

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cvv
```

**关键发现**: 集群状态为‘Degraded’，节点cn1状态为‘Down’。CM日志显示对cn1的心跳检测连续失败。

**考虑的假设**: A4-RC-02, A4-RC-03, A4-RC-01
**排除的假设**: A4-RC-02：通过检查磁盘空间和WAL目录大小，排除了磁盘满的可能性。

### 根因确认 [T+20m]

登录到故障的cn1节点服务器。首先检查数据库进程，发现gaussdb进程不存在。检查操作系统日志（/var/log/messages），发现关键条目：‘Out of memory: Killed process [PID] (gaussdb)’（OB-019）。确认是OOM Killer杀死了CN进程。进一步分析，在进程被杀前，通过历史监控数据发现该CN节点的内存使用率在故障前半小时内从60%急剧上升至99%，并伴随大量swap使用（OB-020）。结合`dbe_perf.session_memory`和`dbe_perf.session_stat`历史快照，发现故障前有多个并发会话执行了涉及大表哈希连接的分析型查询，这些查询的预估内存使用（`work_mem`配置为256MB）在并发下远超节点可用内存，导致进程总内存超限。

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
grep -i 'killed process' /var/log/messages*
```

```sql
grep -i oom /var/log/messages*
```

```sql
free -h
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.session_memory WHERE schemaname != 'pg_catalog' ORDER BY totalsize DESC LIMIT 10;" (在历史监控数据中查询)
```

**确认根因**: A4-RC-01
**证据**: 1. 操作系统日志明确记录gaussdb进程被OOM Killer终止（OB-019）。2. 内存监控曲线显示故障前CN进程内存消耗持续暴涨至触发OOM。3. 结合历史会话内存查询，定位到消耗内存的源头是多个并发的高内存消耗查询。根本原因是应用并发模式突变，导致多个消耗大量work_mem的查询同时执行，CN进程总内存需求超出物理内存上限，触发OOM。

### 修复措施

1. 短期恢复：通过cm_ctl手动启动故障的cn1节点（`cm_ctl start -n cn1`）。集群状态恢复为‘Normal’。通知应用重连。2. 根因治理：a) 优化应用：与开发团队review查询，对相关大表增加合适索引，将哈希连接改为嵌套循环连接（适用场景下），并考虑分批处理数据。b) 调整数据库参数：在cn1节点上临时调低`work_mem`（例如降至128MB），限制单查询内存消耗，并设置`memory_tracking_mode`为‘executor’以更细粒度监控。c) 设置资源管控：创建资源池（Resource Pool），对该类分析型查询进行并发度和内存限制。d) 增强监控：对CN节点的进程内存使用率设置更灵敏的告警阈值。

**修复操作**:

- cm_ctl start -n cn1
- gs_guc reload -Z coordinator -N cn1 -c "work_mem=128MB"
- 创建资源池并绑定用户
- 优化问题SQL，添加索引
