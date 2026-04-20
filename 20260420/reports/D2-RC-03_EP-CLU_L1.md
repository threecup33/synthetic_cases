# 主DN因XID回卷紧急保护进入只读模式导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `autovacuum_freeze_max_age` = `2000000000`
  - `vacuum_freeze_min_age` = `50000000`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 数据库长期运行，事务ID（XID）持续消耗，但未及时执行VACUUM FREEZE操作来回收旧的XID，导致最老事务年龄（oldestXid）持续增长，逼近事务ID回卷（wraparound）的紧急阈值（2^31 - 1,000,000）。
- **OB-049** → **OB-041**: 当XID age达到紧急阈值时，数据库为防止数据丢失，会强制进入只读模式并拒绝所有写事务。在GaussDB主备集群中，主DN进入只读模式后，无法处理任何写请求，导致整个集群对外表现为不可用状态，CM（Cluster Manager）检测到主DN功能异常，但备DN因主DN未崩溃而无法接管，集群陷入停滞。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示GaussDB集群状态为不可用。应用日志显示所有写操作（INSERT/UPDATE/DELETE）均失败，报错“cannot execute INSERT in a read-only transaction”。通过gsql连接主节点执行简单UPDATE测试，确认失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群状态和节点健康度。使用cm_ctl检查集群状态，发现主DN进程运行正常，但状态异常。检查数据库日志（pg_log）寻找线索。

**观察到的现象**: OB-049

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_stat_activity WHERE state='active';"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl显示集群状态为“Normal”，但主备角色正常。gsql查询显示有活跃会话但无异常锁。数据库日志中发现大量警告：“WARNING: database "mydb" must be vacuumed within 177009986 transactions”，“HINT: To avoid a database shutdown, execute a database-wide VACUUM in that database.”。同时发现关键错误：“ERROR: database is not accepting commands to avoid wraparound data loss in database "mydb"”。

**考虑的假设**: A1-RC-04, A3-RC-02
**排除的假设**: A1-RC-04 (DN数据文件损坏)：数据文件损坏通常伴随更具体的页面校验错误(OB-048)或进程崩溃(OB-056)，但当前主DN进程健在且日志无相关报错，可排除。, A3-RC-02 (备DN同步落后超阈值致接管被拒)：此根因会导致主备切换失败或备库拒绝读，但当前问题是主库拒绝写，且cm_ctl未显示切换事件，可排除。

### 根因确认 [T+15m]

根据日志提示，深入检查数据库的事务年龄和autovacuum状态。确认XID age已触发紧急保护机制。

**确认根因**: D2-RC-03
**证据**: 执行关键查询，发现数据库`mydb`的年龄已远超autovacuum_freeze_max_age，并接近事务ID耗尽极限(2^31)。命令：`gsql -d mydb -p 26000 -c "SELECT datname, age(datfrozenxid), current_setting('autovacuum_freeze_max_age') FROM pg_database WHERE datname='mydb';"` 返回结果：datname=mydb, age=2146483640, autovacuum_freeze_max_age=2000000000。年龄(21亿)已超过配置的触发阈值(20亿)，并接近最大值(21.47亿)。结合之前日志中数据库强制进入只读模式的错误，根因为XID wraparound风险未得到及时处理，autovacuum未能在此前成功完成FREEZE操作。

### 修复措施

在单用户模式下对问题数据库执行紧急VACUUM FREEZE操作，以回收事务ID并解除只读限制。操作完成后重启数据库服务恢复写能力。并优化autovacuum配置和监控。

**修复操作**:

- 1. 停止应用，确保无新连接。使用`gsql -d postgres -p 26000`连接，执行`ALTER DATABASE mydb ALLOW_CONNECTIONS false;`断开所有现有连接。
- 2. 以单用户模式启动主DN以执行紧急维护：`gs_ctl single -D /gaussdb/data/dn1`。在单用户会话中执行`VACUUM FREEZE;`。
- 3. 退出单用户模式，正常重启主DN：`gs_ctl restart -D /gaussdb/data/dn1`。
- 4. 验证：连接数据库执行UPDATE测试，成功。检查XID age：`SELECT age(datfrozenxid) FROM pg_database WHERE datname='mydb';`，年龄已大幅降低。
- 5. 长期措施：调整`autovacuum_freeze_max_age`为更保守的值（如1.5亿），增加监控对`pg_database`中age的告警，并定期检查`pg_stat_all_tables`的n_dead_tup和last_autovacuum时间。
