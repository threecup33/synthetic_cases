# 分布式集群因DN数据文件损坏导致查询响应异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: DN进程在读取损坏的数据文件时，遇到无法解析或校验失败的页面，触发内部错误保护机制，导致进程崩溃退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控DN进程状态。当DN进程异常退出后，CM连续多次心跳检测失败，判定该DN节点下线。
- **OB-040** → **OB-004**: 在分布式架构下，CN节点将查询请求路由到所有DN。当一个DN下线，CN需要等待该DN查询超时或重试，导致整体查询响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，核心业务查询接口平均响应时间从毫秒级飙升至10秒以上，大量请求超时。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录CN节点，通过gsql连接数据库，查询当前活跃会话和集群状态。

**观察到的现象**: OB-004, OB-040

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_catalog.pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 发现大量查询状态为‘active’，但执行时间远超正常范围。pgxc_node视图显示DN3节点状态为‘unknown’。cm_ctl查询显示DN3节点状态为‘Down’，CM已将其标记为下线。

**考虑的假设**: A1-RC-02, A1-RC-04
**排除的假设**: A1-RC-02：网络分区致多数派DN失联。排除原因：检查其他DN节点间网络通信正常，且CM与DN3的物理网络链路ping测试正常，非网络分区。

### 根因确认 [T+15m]

登录DN3节点主机，检查数据库进程和日志，定位DN进程退出的原因。

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -n 100 /gaussdb/data/dn3/pg_log/postgresql-*.log
```

```sql
grep -i 'PANIC\|FATAL\|ERROR' /gaussdb/data/dn3/pg_log/postgresql-*.log | tail -20
```

**确认根因**: A1-RC-04
**证据**: 在DN3的数据库日志中发现关键错误信息："PANIC: invalid page in block 12345 of relation base/16384/54321"。这表明数据库进程在尝试读取特定数据文件（OID为54321的表）的第12345个数据块时，遇到了无效或损坏的页面，触发了PANIC级别的错误，直接导致DN进程异常退出。

### 修复措施

由于是单个DN数据文件损坏，且集群为分布式多副本（假设为3副本），数据在其他DN上有冗余。

**修复操作**:

- 1. 使用cm_ctl工具将损坏的DN3节点从集群中隔离：`cm_ctl set --node-id=3 --mode=maintenance`。
- 2. 在其他健康DN节点上，确认损坏表的数据副本完整。
- 3. 在维护模式下，对DN3节点进行数据目录的完整清理和重建：`gs_dropnode -U omm -G dbgrp -h dn3_host` 后，使用 `gs_expand` 或 `gs_sshexkey` 和 `gs_preinstall` 重新加入一个干净的DN节点。
- 4. 集群自动进行数据重分布，从健康副本同步数据到新DN3节点。
- 5. 数据同步完成后，将新DN3节点重新加入集群服务：`cm_ctl set --node-id=3 --mode=normal`。
- 6. 监控集群状态和业务查询响应时间，确认恢复正常。
