# CN节点网络中断导致集群被误判为不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-03** → **OB-040**: CN节点与所有DN节点的网络连接中断，导致CM（Cluster Manager）无法通过CN节点获取DN的心跳和状态信息，CM误判为DN节点集体下线。
- **OB-040** → **OB-041**: CM检测到所有DN节点下线，认为集群已失去所有数据节点，无法提供任何数据服务，因此将集群状态置为不可用（Unavailable），并拒绝所有新的客户端连接请求。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产集群状态为“不可用”。所有业务应用均报告无法连接到数据库，连接池报错“FATAL: The cluster is unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录到集群管理节点，使用cm_ctl工具检查集群状态。发现CM报告所有DN节点状态异常。尝试通过gsql直连CN节点失败。转而通过SSH登录到各物理主机进行检查。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -h cn1 -p 5432 -c "select 1;"
```

```sql
ping -c 3 dn1_ip
```

```sql
ssh root@cn1 "netstat -an | grep :'dn_port'"
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为 `Unavailable`，所有DN节点的状态为 `Unknown` 或 `Down`。2. 从运维网络可以ping通所有DN节点的IP。3. 登录到CN1节点后，发现无法通过`gsql -h dn1_ip`连接到任何DN。使用`netstat`检查发现CN1节点上没有任何到DN端口的ESTABLISHED连接。

**考虑的假设**: A1-RC-02, A4-RC-03
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：被排除，因为从运维网络和CM管理网络测试，所有DN节点之间以及CM与DN之间的网络是通的，且DN进程本身运行正常（通过SSH登录DN主机后`gs_ctl status`确认）。问题局限于CN节点到DN的网络路径。

### 根因确认 [T+15m]

聚焦于CN节点自身的网络配置和状态。检查CN节点的网络接口、路由表和防火墙规则。

**确认根因**: A4-RC-03
**证据**: 在CN1节点上执行 `ip route show` 和 `iptables -L -n -v`。发现用于与DN通信的业务网卡（eth1）的路由条目丢失。进一步检查发现，该节点上近期部署的安全加固脚本错误地清除了自定义路由表，导致CN节点无法将数据包路由到位于不同子网的DN节点。CM管理网络（eth0）正常，因此CM能管理DN，但CN作为协调节点无法与DN建立业务连接。

### 修复措施

修复CN节点的网络路由配置，恢复CN与DN的连接，并重启集群服务。

**修复操作**:

- 在CN1节点上，根据网络规划重新添加通往DN子网的静态路由：`ip route add dn_subnet via gateway dev eth1`。
- 将正确的路由配置写入 `/etc/sysconfig/network-scripts/route-eth1` 文件使其持久化。
- 在CN节点上，重启GaussDB服务以重建与所有DN的连接：`gs_ctl restart -D /gaussdb/data/cn1`。
- 使用 `cm_ctl start` 命令启动集群管理服务，并观察集群状态恢复为 `Normal`。
- 审核并修正导致此问题的安全加固脚本，避免再次误删生产路由。
