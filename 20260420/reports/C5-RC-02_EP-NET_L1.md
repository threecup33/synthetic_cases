# 主备同步数据量激增导致网络带宽饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-NET_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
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
  - `max_wal_senders` = `16`
  - `wal_keep_segments` = `1024`
  - `synchronous_commit` = `on`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-02** → **OB-034**: 主库执行了批量数据导入或大事务更新，产生了远超日常的WAL日志量。这些WAL日志需要通过流复制网络通道发送给备库，导致备库接收和回放WAL的速率跟不上主库产生的速率，复制延迟开始累积并持续升高。
- **OB-034** → **OB-032**: 为了追赶主库的进度，备库的WAL receiver进程会持续请求主库发送积压的WAL日志。主库的WAL sender进程需要将大量WAL数据通过网络发送给备库，导致主备节点间的网络流量激增，网络带宽使用率持续接近物理上限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库主节点（IP: 192.168.1.10）与备节点（IP: 192.168.1.11）之间的网络接口带宽使用率持续超过95%，告警阈值设置为90%。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA首先登录主节点，检查数据库集群状态和网络相关进程。使用 `gsql` 连接数据库，查询主备复制状态。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_current_wal_lsn();"
```

```sql
top -b -n 1 | grep -E '(wal|postgres)'
```

```sql
ss -tnp | grep 5432
```

**关键发现**: 1. `pg_stat_replication` 显示备库的 `replay_lsn` 严重落后于主库的 `pg_current_wal_lsn()`，复制延迟超过10GB。2. `top` 命令显示 `gaussdb` 进程的CPU和内存使用正常，但 `wal sender` 进程持续活跃。3. `ss` 命令显示主库5432端口与备库有大量ESTABLISHED连接，且发送队列（Send-Q）有积压。

**考虑的假设**: C5-RC-04, C5-RC-02
**排除的假设**: C5-RC-04: 网络设备配置不当。通过检查交换机配置和网卡双工模式（`ethtool eth0`），确认网络设备配置正常，无速率限制或双工不匹配问题。

### 根因确认 [T+20m]

DBA进一步分析主库的WAL生成速率和近期业务操作，定位数据量突增的来源。

**确认根因**: C5-RC-02
**证据**: 1. 查询 `dbe_perf.statement` 历史视图，发现约在告警前1小时，有一个来自ETL工具的批量 `INSERT INTO ... SELECT ...` 语句执行完成，该语句一次性插入了数亿行数据。2. 检查 `pg_xlog`（WAL）目录大小，发现其增长速率与网络流量激增的时间点吻合。3. 计算该大事务产生的WAL量（`pg_wal_lsn_diff`），远超日常水平，是导致网络同步流量激增的直接原因。

### 修复措施

1. 短期：监控网络带宽和复制延迟，待积压的WAL同步完成后，网络流量会自动回落至正常水平。2. 长期：与业务方沟通，优化批量数据导入策略，建议分批提交或使用 `COPY` 命令，并避免在业务高峰时段执行。3. 调整告警策略，对WAL生成速率设置监控。

**修复操作**:

- 与业务团队确认批量作业计划
- 建议将大事务拆分为小批量事务执行
- 在数据库监控平台增加对 `pg_stat_replication` 中 `sent_lsn` 与 `replay_lsn` 差值的监控告警
