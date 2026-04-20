# 主库checkpoint期间full_page_writes引发I/O风暴，导致业务查询响应时间周期性飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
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
  - `full_page_writes` = `on`
  - `checkpoint_timeout` = `5min`
  - `checkpoint_completion_target` = `0.9`
  - `shared_buffers` = `32GB`
  - `wal_buffers` = `16MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-02** → **OB-028**: 数据库配置了`full_page_writes = on`，在checkpoint期间，为确保崩溃恢复时数据一致性，需要将每个脏页的完整映像写入WAL日志。这导致checkpoint进程（bgwriter）需要将大量数据（包括未修改的页面部分）同步写入WAL文件，引发磁盘I/O请求量激增，I/O等待队列变长，`await`指标持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续高位，意味着所有需要读写磁盘的数据库操作（如读取数据页、写入WAL日志、创建临时文件等）都被阻塞在I/O子系统队列中。这直接导致执行这些操作的SQL语句响应时间（RT）异常升高，表现为用户查询和应用请求普遍变慢。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，显示核心交易系统的平均查询响应时间（P99）从正常的50ms左右周期性飙升至2秒以上，每次持续约1-2分钟，引发用户投诉。告警时间点与数据库监控显示的周期性I/O峰值高度吻合。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，首先排除应用层和网络问题。通过gsql连接数据库，检查当前活跃会话和慢查询。发现大量不同类型的简单查询（包括点查）都处于`active`状态且执行时间异常。同时，操作系统监控显示磁盘`await`指标在查询变慢期间持续超过100ms（正常<10ms）。

**观察到的现象**: OB-004, OB-028, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE query_duration > '5s';"
```

```sql
iostat -x 1 10 | grep -A1 'Device'
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

**关键发现**: 1. `pg_stat_activity`显示大量活跃查询，但无特定慢SQL模式。2. `iostat`显示磁盘`await`周期性飙升至150ms以上，`%util`接近100%。3. `pg_stat_bgwriter`显示`checkpoints_timed`计数在最近几分钟内显著增加，且`buffers_checkpoint`值很大，表明checkpoint正在刷大量脏页。

**考虑的假设**: C4-RC-01, C4-RC-03, C4-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增): 检查`dbe_perf.statement`历史视图，未发现新的或突增的全表扫描类查询，业务负载平稳。, C4-RC-03 (shared_buffers过小): `shared_buffers`配置为32GB，结合`pg_stat_bgwriter`中`buffers_backend`与`buffers_checkpoint`的比例，以及系统cache命中率监控，判断并非cache miss导致。

### 根因确认 [T+25m]

进一步分析checkpoint行为与I/O的关联。检查数据库关键参数，并观察WAL写入量。发现`full_page_writes`参数为`on`，且每次查询响应时间飙升和`await`升高都精确对应`pg_stat_bgwriter`中`buffers_checkpoint`的写入高峰。结合WAL目录的写入监控，确认在checkpoint期间WAL写入带宽达到磁盘极限。

**确认根因**: C4-RC-02
**证据**: 1. `show full_page_writes;` 返回 `on`。2. 通过连续监控命令 `gsql -c "SELECT pg_current_xlog_insert_location();" && sleep 1` 计算WAL生成速率，发现在checkpoint触发后的短时间内，WAL生成速率是平时的5-10倍，与`full_page_writes`机制相符。3. 将`checkpoint_timeout`临时调大后，异常周期随之延长，证实了周期性I/O风暴与checkpoint的因果关系。

### 修复措施

为缓解checkpoint期间的I/O突发对业务的影响，采取以下措施：1. 优化checkpoint相关参数，平滑I/O。2. 评估在存储具备掉电保护等特性后，关闭`full_page_writes`的可能性。

**修复操作**:

- 使用gsql调整数据库参数: `ALTER SYSTEM SET checkpoint_completion_target = 0.9;` (原为0.5，增加checkpoint平滑度)
- 使用gsql调整数据库参数: `ALTER SYSTEM SET max_wal_size = '4GB';` (原为1GB，减少checkpoint频率)
- 评估存储设备（RAID卡带BBU或全闪存阵列）的掉电保护能力，并计划在业务低峰期进行测试，考虑将`full_page_writes`设置为`off`。
- 增加WAL日志所在磁盘的I/O监控告警阈值。
