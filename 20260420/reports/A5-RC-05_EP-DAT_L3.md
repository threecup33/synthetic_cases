# 容灾倒换因备集群内存不足触发OOM导致集群不可用及误报checksum告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-05_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-05 — 备集群资源不足无法启动 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 4
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `256MB`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-05 | RC | 备集群资源不足无法启动 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-05** → **OB-019**: 容灾倒换时，备集群节点内存资源严重不足（如物理内存远小于主集群配置），当DN进程尝试启动并加载数据到shared_buffers时，内存需求瞬间超过物理内存上限，触发操作系统OOM Killer。
- **OB-019** → **OB-056**: OOM Killer强制终止了备集群DN进程（gaussdb），导致该DN实例异常退出，进程消失。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现备集群的DN进程已不存在，连续多次心跳超时后，CM将该DN标记为下线状态。
- **OB-040** → **OB-041**: 在容灾倒换场景下，备集群本身节点数就少（例如仅2节点），一个DN被CM检测下线后，导致集群无法满足多数派存活要求，整个备集群进入不可用状态，无法对外提供服务。
- **OB-041** → **OB-048**: 在集群不可用状态下，运维人员尝试通过gsql连接进行数据校验或巡检时，连接请求被拒绝或超时。但运维脚本可能在连接失败前，从之前建立的连接中获取到了部分数据页信息，这些信息可能来自故障前的内存缓存或损坏的TCP包，被误报为checksum校验失败。更常见的是，监控系统在集群不可用期间，对之前采集的、但未及时处理的数据进行校验，触发了checksum告警。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA检查了容灾网络链路监控，发现网络带宽和延迟均正常。进一步查询备集群故障前的日志（`/gaussdb/log/pg_log/`），使用 `grep -E 'wal sender|streaming'` 命令，未发现WAL sender进程异常断开或流复制中断的报错。相反，日志显示在DN进程退出前，流复制状态是正常的。这排除了因网络中断导致数据不同步，进而引发启动问题的假设。

## 诊断过程

### 告警触发 [T+0m]

容灾演练启动倒换流程后，监控平台触发告警：在备集群的某个DN上检测到数据页checksum校验失败（OB-048）。同时，Zabbix监控显示该备集群所有节点状态异常。

**观察到的现象**: OB-048

### 排查过程 [T+5m]

DBA首先尝试连接备集群进行验证。使用gsql连接备集群CN，连接失败，提示“无法连接到服务器”。通过ssh登录备集群节点，检查集群状态。

**观察到的现象**: OB-042, OB-041, OB-040

**执行的命令**:

```sql
gsql -h standby_cn_ip -p 25308 -d postgres -U omm -W '******' -c 'select * from pg_stat_replication;'
```

```sql
cm_ctl query
```

```sql
ssh omm@standby_node 'tail -100 /gaussdb/log/cm/cm_agent.log'
```

**关键发现**: gsql连接被拒绝。cm_ctl query显示集群状态为“Unavailable”。CM Agent日志显示有DN状态为“Down”。

**考虑的假设**: A5-RC-01, A5-RC-05
**排除的假设**: A5-RC-01 (证据见red_herrings部分)

### 根因确认 [T+25m]

聚焦于DN下线原因。登录被标记下线的备DN所在主机，检查操作系统日志和数据库日志。

**执行的命令**:

```sql
ssh omm@failed_standby_dn_host 'sudo dmesg | tail -50'
```

```sql
ssh omm@failed_standby_dn_host 'grep -i "killed process" /var/log/messages'
```

```sql
ssh omm@failed_standby_dn_host 'free -h'
```

```sql
ssh omm@failed_standby_dn_host 'cat /gaussdb/data/dbnode/postgresql.conf | grep -E "shared_buffers|work_mem"'
```

**确认根因**: A5-RC-05
**证据**: 1. 操作系统dmesg和/var/log/messages中明确记录："Out of memory: Killed process XXXX (gaussdb)"。2. 该备DN主机物理内存仅为32GB，而其postgresql.conf中配置的shared_buffers为32GB，未为操作系统和其他进程预留足够内存。3. 主集群对应DN的物理内存为64GB。容灾倒换时，备DN进程启动加载数据，瞬间内存需求超过物理上限，触发OOM Killer。

### 修复措施

根本原因是备集群硬件资源（内存）规划不足，且数据库参数配置未适配实际硬件。

**修复操作**:

- 1. 临时方案：调整备集群故障DN的postgresql.conf，将shared_buffers从32GB降低至16GB。
- 2. 使用gs_ctl启动该DN：`gs_ctl start -D /gaussdb/data/dbnode -Z datanode`。
- 3. 观察CM状态恢复：`cm_ctl query`，等待集群状态恢复为Normal。
- 4. 长期方案：申请对备集群进行硬件扩容，将内存升级至与主集群同规格（64GB），并重新评估和调整所有内存相关参数。
