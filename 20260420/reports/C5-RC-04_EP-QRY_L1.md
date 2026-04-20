# 网络双工模式不匹配导致分布式查询性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `enable_stream_operator` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-04** → **OB-032**: 网络交换机端口被误配置为100M半双工模式，而数据库服务器网卡为1G全双工。这种不匹配导致端口频繁发生冲突和重传，有效吞吐量远低于理论值，使得网络带宽使用率在业务流量正常时也持续接近配置上限（100M）。
- **OB-032** → **OB-004**: 由于网络链路有效带宽被限制在100M且存在大量重传，CN节点与DN节点之间、以及DN主备节点之间的数据包传输延迟显著增加。这导致分布式查询计划中，数据在节点间传输（如Stream算子）的时间变长，最终表现为应用端查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，多个业务应用反馈查询响应时间从平时的毫秒级骤升至数秒甚至超时。监控系统显示多个关键业务接口的TP99延迟曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA首先登录到CN节点，使用gsql连接数据库，检查是否有慢查询或锁等待。通过dbe_perf.session_stat视图和dbe_perf.wait_events视图，发现大量会话的等待事件为'Stream'或'NetSend'，而非常见的锁或I/O等待。同时，检查集群状态，发现所有DN进程均在线，但CM监控显示部分DN间心跳延迟有波动。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, sessionid, application_name, state, waiting, wait_event FROM dbe_perf.session_stat WHERE waiting = true;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 10;"
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -c "SELECT pg_sleep(1);" -- 简单测试CN本地响应
```

**关键发现**: 1. 大量活跃会话处于'active'状态，等待事件为'Stream'（数据流传输）。2. CN本地执行简单查询（如pg_sleep）响应正常，排除CN本地资源问题。3. cm_ctl显示集群状态正常，但部分DN间网络延迟指标有告警。

**考虑的假设**: B1-RC-01, C1-RC-01, C5-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查相关慢查询的执行计划（EXPLAIN ANALYZE），计划未发生突变，索引使用正常。, C1-RC-01 (大量并发全表扫描)：服务器CPU使用率仅为40%，未达到瓶颈，且等待事件非CPU密集型。, C5-RC-01 (大量数据复制占用带宽)：检查后台任务，无大规模数据迁移或备份任务在进行。

### 根因确认 [T+45m]

怀疑是网络问题。在CN节点上，使用ping和iperf3测试到各DN节点的网络质量。发现到其中两个DN（DN3, DN4）的延迟不稳定且吞吐量极低。联系系统管理员检查物理网络。管理员登录到接入交换机，发现连接数据库服务器区域的交换机端口配置为100M半双工，而服务器网卡均设置为1G全双工。这种双工模式不匹配是导致有效带宽不足和延迟抖动的根本原因。

**确认根因**: C5-RC-04
**证据**: 1. iperf3测试显示，CN到DN3/DN4的TCP吞吐量仅为~80Mbps，且存在大量重传，远低于1G链路预期。2. 交换机CLI配置显示端口`interface GigabitEthernet 0/24`下配置了`speed 100`和`duplex half`。3. 服务器端`ethtool`命令显示网卡速度为1000Mb/s，双工模式为Full。两者不匹配。

### 修复措施

协调网络管理员，将交换机端口的配置修改为自动协商（auto-negotiation）或强制设置为1G全双工，与服务器端匹配。修改后，网络吞吐量恢复正常，数据库查询延迟回落。

**修复操作**:

- 网络管理员在交换机上执行：`interface GigabitEthernet 0/24` -> `speed auto` -> `duplex auto`
- 在数据库服务器上使用`ethtool`确认网卡协商结果为1000Mb/s Full Duplex。
- 在CN节点上再次使用iperf3测试到DN3/DN4的带宽，确认恢复至~940Mbps。
- 观察业务监控，确认查询响应时间TP99指标恢复正常水平。
