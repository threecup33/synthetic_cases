# 分布式集群因单DN磁盘故障导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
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
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: DN所在节点的磁盘发生物理故障（如坏道），导致数据库进程无法正常读写数据文件或WAL日志，进程因I/O错误而崩溃退出。
- **OB-056** → **OB-040**: 集群管理组件（CM）通过心跳机制监控DN进程状态。当DN进程异常退出后，CM无法收到该DN的心跳响应，连续超时后，CM判定该DN节点下线，并更新集群状态。
- **OB-040** → **OB-004**: 在分布式架构下，部分数据分片（Shard）存储在故障的DN上。当CM将该DN标记为下线后，集群进入降级运行状态。查询请求路由到包含该故障DN分片的CN时，CN无法连接到该DN，导致查询失败或需要重试，整体响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，用户投诉核心交易页面加载缓慢。DBA通过监控大盘发现，数据库集群的平均查询响应时间（P99）从正常的50ms飙升至5秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到协调节点（CN），使用gsql连接数据库，检查当前活动会话和慢查询。发现大量查询状态为‘active’，但执行时间远超平时。进一步检查集群状态。

**观察到的现象**: OB-040, OB-043

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -c "SELECT node_name, node_type, node_host, node_port, state FROM pgxc_node;"
```

**关键发现**: 1. 慢查询日志显示，超时的查询都涉及同一个业务表‘t_order’。2. cm_ctl查询显示，集群状态为‘Degraded’，DN3节点状态为‘Down’。3. pgxc_node视图中，DN3的状态为‘d’。

**考虑的假设**: A2-RC-02, A2-RC-03, A4-RC-03
**排除的假设**: A2-RC-03 (少数派DN网络中断)：通过SSH登录DN3所在物理机成功，网络连通性测试正常，排除网络问题。, A4-RC-03 (CN与DN连接中断)：检查CN日志，发现与DN3的连接失败错误，但这是DN3下线后的结果，而非原因。

### 根因确认 [T+15m]

DBA登录到DN3所在服务器，尝试手动启动DN进程，并检查操作系统日志。

**执行的命令**:

```sql
ssh dn3_host "tail -100 /var/log/messages"
```

```sql
ssh dn3_host "cd /gaussdb/data/dn1; gs_ctl start -D ."
```

```sql
ssh dn3_host "dmesg | tail -50"
```

**确认根因**: A2-RC-02
**证据**: 1. 操作系统日志（/var/log/messages）显示大量磁盘I/O错误和S.M.A.R.T.告警，指向存储设备/dev/sdb。2. 手动启动DN进程失败，日志报错‘could not open file ‘base/16384/12345’: Input/output error’。3. dmesg输出确认了底层块设备的I/O故障。结合CM之前检测到DN3下线（OB-040），确认根因为DN3所在服务器的磁盘硬件故障。

### 修复措施

由于是少数派DN故障，集群处于降级状态但核心业务仍可运行。立即启动应急预案。

**修复操作**:

- 1. 联系基础设施团队，对故障服务器进行硬件隔离和磁盘更换。
- 2. 在CM管理界面上，将故障的DN3节点标记为‘不可用’，防止自动恢复尝试干扰。
- 3. 根据备份策略，使用gs_basebackup从健康的同AZ备DN重建一个新的DN实例到备用服务器。
- 4. 使用cm_ctl工具将新重建的DN节点加入集群，并等待数据同步完成。
- 5. 数据同步完成后，切换业务流量，恢复集群全容量状态。
- 6. 复盘并建议增强磁盘硬件监控和预警。
