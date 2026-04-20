# 备DN磁盘故障导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: 备DN所在节点的磁盘发生物理故障（如坏道），导致数据库进程在尝试读写数据文件或WAL日志时遭遇I/O错误，进程因无法继续运行而异常退出。
- **OB-056** → **OB-034**: 备DN进程异常退出后，主DN上的WAL sender进程因无法向备DN发送WAL日志而断开。主库产生的WAL日志无法被该备库接收和回放，导致该备库的replay_lsn停滞不前，与主库的sent_lsn差距（即复制延迟）持续增大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中一个数据分片（DN）的主备复制延迟持续升高，且无恢复迹象。告警显示备DN `dn_6002_standby` 的延迟已超过30分钟。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主DN节点，检查复制状态和备库进程。

**观察到的现象**: OB-035, OB-056

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name LIKE '%dn_6002%';"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.global_replication_status WHERE remote_name LIKE '%dn_6002%';"
```

```sql
ssh standby_node "cm_ctl query -Cv -d /gaussdb/data/dn1"
```

```sql
ssh standby_node "ps aux | grep gaussdb | grep dn_6002"
```

**关键发现**: 1. 主DN `dn_6001` 上查询 `pg_stat_replication`，发现对应 `dn_6002_standby` 的WAL sender进程不存在。2. `dbe_perf.global_replication_status` 显示 `dn_6002` 的 `replay_lsn` 长时间未更新。3. 在备节点上通过 `cm_ctl query` 发现 `dn_6002` 实例状态为 `Down`。4. 在备节点上未找到 `dn_6002` 的数据库进程。

**考虑的假设**: A2-RC-03, A2-RC-02
**排除的假设**: A2-RC-03。初步怀疑是网络中断导致备DN失联。但检查备节点网络（`ping`、`ss -tn`）发现与主DN网络连通性正常，且同节点其他服务网络正常，初步排除网络问题。

### 根因确认 [T+20m]

检查备DN `dn_6002` 的日志文件，定位进程退出的原因。

**执行的命令**:

```sql
ssh standby_node "tail -n 100 /gaussdb/data/dn_6002/pg_log/postgresql-$(date +%Y-%m-%d).log"
```

```sql
ssh standby_node "dmesg | tail -50"
```

```sql
ssh standby_node "smartctl -a /dev/sdb"
```

**确认根因**: A2-RC-02
**证据**: 1. 备DN日志 (`pg_log`) 中最后几条记录显示大量 `could not read block XXX in file "base/16384/12345": read only 0 of 8192 bytes` 和 `FATAL:  could not open file "pg_xlog/0000000100000001000000A2": No such file or directory` 错误，表明进程在读取数据文件时遭遇I/O错误。2. 操作系统 `dmesg` 日志中发现对应磁盘 `/dev/sdb` 有 `I/O error` 和 `medium error` 报告。3. 使用 `smartctl` 检查磁盘 `/dev/sdb` 的SMART状态，确认多项错误计数激增，判定为磁盘硬件故障。

### 修复措施

由于是少数派DN故障，集群仍可降级运行（`synchronous_commit` 设置为 `remote_apply` 的会话会等待，但设置为 `on` 的会话在 `ANY 1` 策略下仍可提交）。立即进行故障恢复。

**修复操作**:

- 1. 联系基础设施团队，更换故障磁盘硬件。
- 2. 使用 `gs_dropnode` 移除故障的备DN节点（需评估数据分片冗余）。
- 3. 在新磁盘上重新初始化数据目录，使用 `gs_ctl build -b full` 从当前主DN `dn_6001` 重建备DN `dn_6002`。
- 4. 重建完成后，通过 `cm_ctl start` 启动新的备DN，并验证主备复制状态恢复正常。
- 5. 检查集群状态 `cm_ctl query -Cvd`，确认所有DN实例状态为 `Normal`。
