# shared_buffers配置过高导致磁盘I/O瓶颈，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-01** → **OB-028**: shared_buffers配置过高（例如，超过物理内存的70%），导致操作系统文件缓存（OS cache）可用内存严重不足。当数据库需要读取不在shared_buffers中的数据页时，无法从OS cache中命中，必须直接从磁盘读取，导致磁盘I/O等待时间（await）急剧升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续处于高位，意味着每个I/O请求的响应时间变长。数据库查询（尤其是涉及大量数据扫描的查询）需要频繁进行物理I/O，这些高延迟的I/O操作累积，导致整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，DBA收到应用监控告警，多个核心业务查询响应时间（P95）从平时的200ms左右飙升至5秒以上，部分查询超时，引发用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, client_addr, state, count(*) FROM dbe_perf.session_stat GROUP BY datname, usename, client_addr, state;"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 1. 活动会话数正常，未发现大量锁等待（OB-010）或长事务（OB-013）。2. CPU使用率（OB-016）约60%，未达到瓶颈。3. iostat显示磁盘await指标持续在100ms以上，远超正常值（<10ms），%util接近100%。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-01（随机读负载突增）, C4-RC-02（checkpoint影响）, C4-RC-03（shared_buffers过小）

### 根因确认 [T+30m]

DBA怀疑是内存配置问题导致I/O压力增大。检查数据库内存配置和操作系统内存使用情况。

**确认根因**: C2-RC-01
**证据**: 1. 通过 `gsql -d postgres -c 'SHOW shared_buffers;'` 确认 shared_buffers 配置为 32GB。2. 服务器物理内存为 48GB。3. 通过 `free -h` 和 `cat /proc/meminfo` 查看，发现操作系统可用内存（free + buffers/cache）仅剩约 2GB，而 cached 部分非常小（<1GB），表明OS cache几乎被挤占殆尽。4. 查询 `dbe_perf.statement` 视图，发现响应时间慢的查询都涉及对大表的顺序扫描（OB-001），这些扫描本应受益于OS cache，但因OS cache不足而被迫进行大量物理I/O。

### 修复措施

动态调整 shared_buffers 参数，并规划后续优化。

**修复操作**:

- 使用 gsql 连接数据库，执行 `ALTER SYSTEM SET shared_buffers TO '16GB';`
- 执行 `SELECT pg_reload_conf();` 使配置生效（注意：shared_buffers需要重启才能完全生效，但动态调整可部分缓解）。
- 安排业务低峰期重启数据库实例，使新的 shared_buffers（16GB）配置完全生效。
- 重启后监控显示，磁盘 await 降至 5ms 以下，查询响应时间恢复正常。
