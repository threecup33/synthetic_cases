# 应用缓存失效机制故障导致备库负载激增及查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `work_mem` = `4MB`
  - `max_connections` = `1000`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-04** → **OB-034**: 应用层缓存未失效，导致大量读请求绕过主库直接访问备库，备库的读负载激增，其WAL回放进程（WAL Receiver/Apply）因资源争抢而落后于主库的WAL发送进程（WAL Sender），复制延迟持续升高。
- **OB-034** → **OB-002**: 备库因复制延迟导致其数据版本落后于主库。当应用查询带有缓存标记的过期数据时，备库需要执行更复杂的查询计划（如全表扫描或大范围索引扫描）来定位数据，这些查询在备库上执行时，由于work_mem配置不足或查询本身复杂，导致大量中间结果集溢出到磁盘，生成临时文件。
- **OB-002** → **OB-004**: 查询执行过程中产生大量磁盘I/O操作（读写临时文件），严重拖慢了查询的执行速度，导致最终返回给应用的响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间从平均50ms飙升至5秒以上，触发应用超时，用户投诉页面加载缓慢。告警集中在上午业务高峰时段。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录数据库，检查主库负载和慢查询。发现主库负载正常，但通过`gsql`连接备库执行`SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat%';`，观察到备库存在大量活跃的复杂查询，且`wait_event`多为`DataFileRead`。进一步检查备库的`pg_stat_database`和`pg_stat_bgwriter`，未发现明显异常。但注意到`dbe_perf.global_threadpool_status`显示备库的线程池队列有轻微积压。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat%' LIMIT 10;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT datname, xact_commit, tup_returned, tup_fetched FROM pg_stat_database WHERE datname='myappdb';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

**关键发现**: 备库存在大量活跃查询，I/O等待明显。主库负载正常。初步怀疑问题出在备库。

**考虑的假设**: B1-RC-01, B1-RC-04
**排除的假设**: B1-RC-01：检查相关表的索引状态正常，执行计划未突变。B1-RC-04：调整work_mem后，单个查询性能有改善，但整体负载和延迟未根本解决，且临时文件仍在生成。

### 根因确认 [T+45m]

DBA深入分析备库查询的来源和模式。通过`pg_stat_statements`发现这些慢查询都涉及几个特定的、数据更新频繁的表。检查主备复制状态：`gsql -d postgres -p 26000 -c \"SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;\"` 在主库执行，发现备库的`replay_lsn`持续落后`sent_lsn`超过1GB，且延迟在增长（OB-034）。同时，在备库执行`SELECT * FROM dbe_perf.session_stat_activity WHERE query LIKE '%temp%' OR query LIKE '%sort%';`并结合`pg_stat_activity`中的`temp_files`和`temp_bytes`字段，确认大量查询正在生成临时文件（OB-002）。与应用架构师沟通后得知，为了减轻主库压力，应用层引入了读写分离和本地缓存。当缓存失效时，应用会去备库读取数据。但近期缓存服务的某个失效监听器（Listener）发生故障，导致大量本应访问主库或已更新缓存的数据请求，因缓存标记过期而错误地路由到了备库。备库不仅要处理正常的只读流量，还要额外承担这批本应由主库或缓存处理的“过期数据查询”，且由于数据版本落后，这些查询执行效率低下，产生大量临时文件，最终拖慢响应。

**确认根因**: D1-RC-04
**证据**: 1. 主备复制延迟持续升高且与查询劣化时间点吻合。2. 备库上观测到大量生成临时文件的查询，且查询模式与缓存失效后的数据获取逻辑匹配。3. 与应用团队确认，其缓存失效监听器日志显示在故障时段有大量错误和超时，导致缓存失效信号未能正确广播。4. 临时禁用应用缓存失效机制（或修复监听器）并重启应用服务后，备库负载和查询延迟迅速恢复正常，复制延迟也开始下降。

### 修复措施

修复应用层缓存失效机制，并优化数据库配置以增强鲁棒性。

**修复操作**:

- 1. 应用团队修复了缓存失效监听器（Listener）的故障，确保数据更新后缓存能及时失效。
- 2. 作为临时缓解，在数据库层面，适当调大了备库的`work_mem`参数（例如从4MB调整到16MB），以减少因复杂查询导致的临时文件生成。
- 3. 在应用配置中，为访问备库的查询设置更短的超时时间，并实现熔断机制，当备库延迟过高时自动降级或切回主库。
- 4. 建议应用架构评估缓存策略，增加对备库复制延迟的感知，在高延迟时避免将关键读请求路由至备库。
