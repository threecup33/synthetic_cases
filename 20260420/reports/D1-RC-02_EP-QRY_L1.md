# 读写分离中间件误读高延迟备库导致应用查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_receiver_timeout` = `60s`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件（或应用连接池）的健康检查机制配置不当，未能及时感知备库复制延迟，仍将其标记为健康节点并分配读请求。
- **OB-034** → **OB-004**: 读请求被路由到高延迟备库，查询需要等待备库回放到最新数据才能返回结果，导致查询响应时间显著增加，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个只读业务接口的响应时间从平均50ms飙升至5秒以上，触发大量超时告警。用户投诉部分页面数据加载缓慢或失败。DBA通过gsql连接到主库，执行简单查询确认主库本身响应正常。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先怀疑是主库性能问题。检查主库负载（CPU、IO）、锁等待（pg_locks）、活跃会话（dbe_perf.session_stat_activity）均未发现异常。检查慢查询日志（pg_log），发现超时的查询语句本身很简单（如SELECT * FROM config_table WHERE id=1），在主库执行仅需几毫秒。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, usename, application_name, state, query FROM dbe_perf.session_stat_activity WHERE state='active' AND query NOT LIKE '%dbe_perf%';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_locks WHERE granted = false;"
```

```sql
tail -n 100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -E '(duration|slow)'
```

**关键发现**: 主库负载低，无锁等待，简单查询在主库执行极快。但应用日志显示查询来源IP并非直连主库，而是通过一个读写分离代理（如HAProxy或ShardingSphere-Proxy）。

**考虑的假设**: B1-RC-01, B2-RC-01
**排除的假设**: B1-RC-01（缺少索引）：查询在主库执行计划良好，无需索引优化。, B2-RC-01（等待行锁）：主库未发现锁等待。

### 根因确认 [T+25m]

DBA登录到读写分离代理的管理界面，查看其路由的后端节点状态。发现两个备库节点均被标记为"UP"。随后，DBA直接连接到两个备库地址进行验证。

**确认根因**: D1-RC-02
**证据**: 1. 在备库1执行 `gsql -d postgres -h standby1 -p 26000 -c "SELECT pg_last_xlog_replay_location(), pg_last_xlog_receive_location();"` 并与主库的 `pg_current_xlog_location()` 对比，发现延迟极小（几KB）。查询响应正常。
2. 在备库2执行相同命令，发现 `pg_last_xlog_replay_location()` 严重落后于接收位置，延迟达到数GB。在该备库上执行业务查询，需要等待很长时间才能返回，与告警现象吻合。
3. 检查读写分离代理配置，发现其健康检查仅为TCP端口连通性检查（如`telnet 26000`），未执行真正的数据库状态检查（如`SELECT 1`或检查复制延迟）。因此，即使备库2复制延迟很高，只要进程在监听端口，就被认为是健康节点，导致读请求被错误路由。

### 修复措施

修复措施分为临时和长期。

**修复操作**:

- 【临时】在读写分离代理配置中，手动将高延迟的备库2下线（标记为`DOWN`或`MAINT`），将读流量全部导向主库和健康的备库1。
- 【长期】修改读写分离代理的健康检查脚本，从简单的端口检查升级为执行SQL查询（如`SELECT 1 FROM pg_stat_get_wal_receiver() WHERE receiver_replay_lsn != '0/0' AND pg_wal_lsn_diff(pg_current_wal_lsn(), receiver_replay_lsn) < 104857600;` 检查延迟是否小于100MB），并设置合理的检查间隔与失败阈值。
- 同时，排查导致备库2产生高延迟的根本原因（如网络带宽、备库IO性能、大事务等），并予以解决。
