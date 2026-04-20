# 业务查询拉取全表数据导致网络拥塞及查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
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
  - `max_connections` = `1000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用执行了未带分页或过滤条件的查询，从数据库CN节点拉取了数百万行数据，导致CN与客户端之间的网络出口流量激增，迅速占满网络接口带宽。
- **OB-032** → **OB-033**: 网络接口带宽持续饱和，导致网络交换机/网卡缓冲区溢出，数据包被丢弃，从而引发TCP重传，表现为网络设备丢包率上升。
- **OB-033** → **OB-004**: 网络丢包和重传导致应用与数据库CN节点之间的TCP连接传输效率急剧下降，查询结果集在网络层传输耗时大幅增加，最终表现为应用端感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示多个业务应用的数据库查询响应时间（P99）在10分钟内从正常的200ms飙升至15秒以上，大量请求超时，用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到其中一个Coordinator节点(CN)，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-004, OB-032, OB-033

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query_start, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement ORDER BY total_elapsed_time DESC LIMIT 10;"
```

```sql
top -b -n 1 | head -20
```

```sql
sar -n DEV 1 5
```

**关键发现**: 1. `dbe_perf.session_stat` 显示有多个来自同一应用的会话长时间处于‘active’状态，执行相同的SELECT * FROM large_table语句。2. `dbe_perf.statement` 显示该语句总耗时和返回行数异常高（返回行数超过500万）。3. `top` 显示CN节点CPU和内存使用率正常。4. `sar` 显示CN节点的eth0网卡发送带宽利用率持续在95%以上，接收包错误和丢包数（err/s, drop/s）显著上升。

**考虑的假设**: B1-RC-01, B1-RC-04, C1-RC-01, C5-RC-03
**排除的假设**: B1-RC-01 (缺少必要索引)：查询计划显示是简单的全表扫描，但表本身不大，且CN节点CPU和I/O负载不高，不符合典型索引缺失导致的性能退化特征。, B1-RC-04 (work_mem不足致磁盘排序)：查询语句是SELECT *，没有排序或哈希操作，且系统未生成临时文件。, C1-RC-01 (大量并发全表扫描)：虽然存在全表扫描，但CN节点CPU使用率并未达到瓶颈，排除了CPU资源争抢导致延迟的主因。

### 根因确认 [T+20m]

结合网络监控数据和SQL分析，定位到根本问题在于应用程序的查询逻辑。

**确认根因**: C5-RC-03
**证据**: 1. 网络监控历史图显示，在查询响应时间开始飙升的时间点，CN节点的出向网络流量同步出现尖峰，带宽利用率达到物理上限。2. 分析问题SQL（`SELECT * FROM large_table`），确认其返回结果集大小约为500万行 * 每行约2KB ≈ 10GB。3. 与应用开发人员确认，该查询是一个新上线的报表功能，忘记添加分页（LIMIT）和必要的WHERE过滤条件，导致一次性拉取全表数据。4. 在CN节点上使用`tcpdump`抓取发往应用服务器的数据包，确认存在大量TCP重传，与`sar`观察到的丢包现象吻合。

### 修复措施

立即终止问题查询并修复应用逻辑，同时考虑短期防护措施。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE query LIKE '%SELECT * FROM large_table%' AND state='active';` 终止正在执行的异常查询会话。
- 联系应用团队紧急修复代码，为报表查询添加分页（LIMIT/OFFSET）和业务时间过滤条件。
- 在数据库层面，考虑对特定用户或应用设置`statement_timeout`或`max_result_size`参数，防止类似查询再次拖垮网络。
- 建议运维团队评估是否需要扩容CN节点的网络带宽，或对关键业务流量进行QoS保障。
