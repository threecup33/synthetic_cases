# 跨版本gs_restore触发主DN崩溃致集群降级与查询RT飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-04 — 版本兼容性问题 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.3
- 关键配置:
  - `archive_mode` = `on`
  - `synchronous_standby_names` = `*`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-04 | RC | 版本兼容性问题 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-04** → **OB-056**: 运维人员在主DN上执行了从低版本（5.0.0）备份恢复的gs_restore操作，该备份文件包含新版本（5.0.3）不兼容的内部数据结构或系统函数，导致主DN进程在尝试处理这些不兼容对象时发生段错误（Segmentation Fault）而异常退出。
- **OB-056** → **OB-040**: 主DN进程异常退出后，集群管理器（CM）通过心跳机制检测到该DN节点无响应，连续超时后，CM将其标记为下线状态。
- **OB-040** → **OB-043**: 由于是主备部署，主DN下线后，CM尝试触发备DN升主。但在升主过程中，备DN需要回放完所有WAL日志并完成状态切换。在此期间，集群无法提供完整的读写服务，进入降级运行状态，只读查询可能被路由到备库，但写操作全部阻塞。
- **OB-043** → **OB-005**: 集群降级运行期间，所有发往原主DN（现已下线）的写事务连接被重置或长时间等待新的主DN就绪，在应用端表现为语句长时间处于‘running’状态但无任何进展。同时，部分被路由到正在升主的备库的查询，也会因为备库处于回放和状态切换的关键阶段而被阻塞。
- **OB-005** → **OB-004**: 大量写事务和部分读查询被长时间阻塞，无法返回结果。从应用和用户视角看，整体查询（包括读和写）的响应时间（RT）急剧升高，甚至超时。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-056, OB-040
- 排除证据: DBA检查了运维操作（gs_restore）前的环境：1) 使用 `df -h` 确认数据目录和备份目标路径磁盘空间充足，排除磁盘满。2) 使用 `free -m` 确认系统内存充足，且pg_log中无OOM Killer记录。3) 使用 `gsql -d postgres -c "SELECT usename FROM pg_user WHERE usename='restore_user';"` 确认执行恢复的操作员账号存在且具有CREATEDB权限。4) 检查网络连通性，主备节点间 `ping` 和指定端口 `telnet` 均正常。所有前置条件均符合，故排除此假设。

## 诊断过程

### 告警触发 [T+0m]

应用监控平台触发大量数据库查询超时告警，业务方反馈核心交易页面加载缓慢，部分提交操作卡住。DBA通过监控大盘看到数据库平均响应时间从平时的50ms飙升至5s以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录数据库，尝试分析当前活跃会话。发现大量会话状态为‘active’，但执行时间远超平常。同时，通过集群管理工具查看集群状态。

**观察到的现象**: OB-005, OB-043, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query -cms
```

**关键发现**: 1) gsql查询显示多个会话长时间处于‘active’状态但无结果返回（OB-005）。2) `cm_ctl query` 显示集群状态为‘Degraded’，原主DN（node1）状态为‘Down’，备DN（node2）状态为‘Pending’（正在升主）。确认了OB-043和OB-040。

**考虑的假设**: E3-RC-01, A1-RC-03, E3-RC-04
**排除的假设**: E3-RC-01 (通过检查磁盘、内存、权限、网络等前置条件均正常，证据见red_herrings), A1-RC-03 (立即登录原主DN节点，检查系统日志/var/log/messages和磁盘SMART状态，未发现硬件错误告警)

### 根因确认 [T+25m]

DBA登录已下线的主DN节点（node1），检查GaussDB日志寻找其崩溃原因。同时，询问运维团队是否在故障前执行过任何操作。

**确认根因**: E3-RC-04
**证据**: 1) 查看主DN的pg_log日志（`tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log`），发现关键错误：`FATAL:  invalid memory alloc request size 18446744073709551615` 和 `LOG:  server process (PID 38421) was terminated by signal 11: Segmentation fault`，随后进程退出。这指向了内存操作异常，常与内部数据结构损坏有关。2) 与运维团队确认，在故障发生前约2分钟，他们使用 `gs_restore -d db1 backup.dmp` 命令恢复了一个从另一个环境（版本为openGauss 5.0.0）导出的逻辑备份，以迁移部分测试数据。3) 对比版本发布说明，发现5.0.1版本对系统表`pg_attrdef`的内部存储格式进行了不兼容的优化。从5.0.0备份中恢复的该表定义，在5.0.3版本中解析时触发了内存计算错误，导致主DN进程崩溃（OB-056）。

### 修复措施

1) 由于集群已自动完成故障切换，备DN（node2）已成功升主，首先确保新主库运行稳定，业务连接逐步恢复。2) 在原主DN节点（node1）上，清理因崩溃可能导致的不完整状态：`rm -f /gaussdb/data/db1/postmaster.pid`。3) 使用 `gs_ctl build -D /gaussdb/data/db1 -b full` 命令，以当前新主库（node2）为源，重建node1作为新的备库。4) 制定规范：禁止直接使用gs_dump/gs_restore进行跨次要版本（如5.0.x之间）的数据迁移，必须使用gs_basebackup进行物理备份恢复，或确保源和目标数据库版本完全一致。

**修复操作**:

- 确认新主库服务正常
- 清理原主DN残留进程文件
- 重建故障节点为备库
- 制定版本兼容性操作规范
