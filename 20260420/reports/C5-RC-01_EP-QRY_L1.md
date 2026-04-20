# 跨机房逻辑备份占用带宽导致业务查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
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
  - `max_connections` = `1000`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 运维人员使用 gs_dump 进行跨机房全库逻辑备份，备份数据流通过业务网络传输，持续占用大量网络带宽，导致网络接口带宽使用率接近物理上限。
- **OB-032** → **OB-004**: 网络带宽被备份任务饱和占用，导致应用与数据库之间的正常查询/事务请求的网络包传输延迟（RTT）显著增加，并可能出现丢包重传，最终表现为应用端感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控系统触发大量超时告警，多个核心服务的数据库查询响应时间（P99）从平时的50ms左右飙升至5秒以上，用户投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，检查数据库内部状态，未发现明显的锁等待、慢SQL执行计划突变或资源（CPU/内存/磁盘IO）瓶颈。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, now() - xact_start AS duration FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, idx_scan FROM pg_stat_user_tables ORDER BY seq_scan DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_memory_info ORDER BY cpu_time DESC LIMIT 5;"
```

**关键发现**: 数据库内部活动会话正常，未发现长时间运行的事务或全表扫描激增。CPU和内存使用率均在合理范围内（CPU<60%，内存<70%）。

**考虑的假设**: B1-RC-01, B1-RC-02, C1-RC-01
**排除的假设**: B1-RC-01（缺少索引）、B1-RC-02（统计信息滞后）、C1-RC-01（CPU争抢）均被排除，因为查询计划未变且系统资源监控未显示瓶颈。

### 根因确认 [T+15m]

将排查范围扩大到数据库服务器和网络层面。检查操作系统网络指标，发现数据库服务器出向网卡带宽持续跑满。进一步定位到占用带宽的进程。

**确认根因**: C5-RC-01
**证据**: 1. 执行 `iftop -P` 命令发现，数据库服务器与远端备份存储服务器IP之间存在持续稳定的高带宽数据流。
2. 通过 `ps aux | grep gs_dump` 确认，正是运维团队在执行的跨机房全库逻辑备份命令（`gs_dump -F c -f /nfs/backup/xxx.dmp -h <remote_host> -p 26000 postgres`）占用了几乎全部可用带宽。
3. 网络监控历史图显示，备份开始时间与业务查询响应时间开始升高的时间点完全吻合。

### 修复措施

立即与运维团队沟通，暂停或限速该备份任务。评估后，决定在业务低峰期使用网络限速工具进行备份，并规划独立的备份网络通道。

**修复操作**:

- 1. 使用 `kill` 命令终止当前 gs_dump 进程。
- 2. 业务查询响应时间在1分钟内恢复正常。
- 3. 制定新的备份策略：使用 `gs_dump` 时增加 `--jobs` 参数并配合 `trickle` 或 `wondershaper` 进行网络限速，且安排在凌晨02:00-04:00执行。
