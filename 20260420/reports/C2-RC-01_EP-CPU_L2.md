# shared_buffers配置过高导致OS cache不足引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `64GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-01** → **OB-028**: shared_buffers配置过高（如64GB），占用了绝大部分物理内存，导致操作系统文件缓存（OS cache）可用内存严重不足。当数据库需要读取不在shared_buffers中的数据页时，无法从OS cache命中，必须从磁盘进行物理I/O，导致磁盘I/O等待率（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待率高，意味着每个需要磁盘I/O的查询操作（如全表扫描、索引扫描）的响应时间都会显著增加，因为大量时间花费在等待磁盘数据返回上，导致整体查询响应时间异常升高。
- **OB-004** → **OB-016**: 查询响应时间升高，导致单位时间内完成的查询数量减少。为了处理积压的查询请求，数据库进程（如backend进程）会持续处于活跃状态，不断发起I/O请求并等待结果，CPU在用户态和内核态（处理I/O系统调用）之间频繁切换，且进程调度队列变长，使得CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，且Load Average达到32（服务器为16核）。业务反馈应用查询响应缓慢。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录主节点，首先检查当前活跃会话和慢查询。使用gsql连接数据库，查询dbe_perf.session_stat视图。发现大量会话状态为‘active’，且执行时间较长。进一步使用iostat命令检查磁盘I/O状态。

**观察到的现象**: OB-018, OB-028, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, client_addr, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. 存在多个长时间运行的查询，涉及对大表的全表扫描和聚合操作。2. iostat显示磁盘await指标持续在100ms以上，远高于正常水平（<10ms），%util接近100%。

**考虑的假设**: C1-RC-01, C4-RC-01
**排除的假设**: C1-RC-01：虽然有全表扫描，但查询计划并未突变，且历史同期负载类似但CPU未如此高。C4-RC-01：存储硬件近期无变更，且备库I/O正常，排除硬件退化。

### 根因确认 [T+20m]

怀疑是内存配置问题导致I/O瓶颈。检查数据库内存配置和操作系统内存使用情况。通过free命令和查询数据库参数确认。

**确认根因**: C2-RC-01
**证据**: 1. 执行 `free -g` 显示总内存128G，used 126G，free仅剩不到2G，buff/cache非常低（仅约1G）。这与高shared_buffers配置不符。2. 执行 `gsql -d postgres -c 'SHOW shared_buffers;'` 显示 shared_buffers = 64GB。3. 计算：64GB shared_buffers + 其他进程内存（约数GB）几乎占满128G物理内存，导致操作系统几乎没有可用内存用于文件缓存（OS cache）。所有未在shared_buffers中的数据访问都需直接物理I/O，引发高I/O等待和高CPU消耗。

### 修复措施

动态调整shared_buffers参数，并重启数据库实例使配置生效。

**修复操作**:

- 1. 使用gsql连接数据库，修改shared_buffers参数为更合理的值（如32GB，约为总内存的1/4）：`ALTER SYSTEM SET shared_buffers TO '32GB';`
- 2. 在业务低峰期，使用gs_ctl重启主节点：`gs_ctl restart -D /gaussdb/data/dn1 -M primary`
- 3. 重启后监控显示磁盘await降至正常水平（~5ms），CPU使用率回落至40%左右，查询响应时间恢复正常。
