# 备DN数据文件损坏导致进程反复崩溃与复制延迟飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_standby_names` = `'ANY 1(node1)'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: 备DN在回放主DN发送的WAL日志时，尝试读取或写入某个已损坏的数据文件（如表文件、索引文件），导致进程遇到无法处理的I/O错误或数据校验失败，从而触发进程崩溃退出。
- **OB-056** → **OB-034**: 备DN进程崩溃后，主DN的WAL sender进程因对端连接断开而停止发送WAL日志。备DN进程被CM（Cluster Manager）自动重启后，需要从崩溃前的检查点开始重新追赶WAL，导致回放位置（replay_lsn）与主DN发送位置（sent_lsn）之间的差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间的复制延迟（replication lag）持续升高，已超过设定的5分钟阈值，且延迟曲线呈线性增长趋势。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，通过系统视图检查复制状态。发现备库状态为 'streaming'，但 sent_lsn 与 replay_lsn 差距巨大且持续扩大。进一步检查备库日志，发现备库的gaussdb进程存在反复重启的记录。

**观察到的现象**: OB-034, OB-056

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_get_senders_flush_position();"
```

```sql
ssh standby_node 'tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log'
```

**关键发现**: 主库pg_stat_replication视图中，备库的replay_lsn长时间停滞不前。备库日志中频繁出现 'FATAL:  could not read block 12345 in file "base/16384/25678": read only 0 of 8192 bytes' 或类似的数据文件读取错误，紧接着是进程退出的日志。

**考虑的假设**: A1-RC-02, E1-RC-01, A1-RC-04
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：网络连通性测试（ping, telnet 端口）正常，主备间TCP连接可建立，排除网络问题。, E1-RC-01 (网络带宽不足致同步延迟)：监控显示网络带宽使用率正常，且延迟原因是备库回放进程反复重启，而非持续追赶缓慢。

### 根因确认 [T+20m]

根据备库日志中明确的数据文件读取错误信息，确认是存储层问题。尝试在备库上对报错的文件进行读取测试，确认文件损坏。

**确认根因**: A1-RC-04
**证据**: 1. 备库日志中反复出现特定数据文件（'base/16384/25678'）的读取失败FATAL错误，这是进程崩溃的直接原因。2. 在备库上执行 'dd if=/gaussdb/data/base/16384/25678 of=/dev/null bs=8192 count=10 skip=12340' 命令，在特定偏移附近确认读取失败或返回错误数据，直接证明了该数据文件块损坏。3. 主库对应数据文件正常，表明损坏发生在备库本地存储。

### 修复措施

由于是备库单点文件损坏，采用重建备库的方式恢复。

**修复操作**:

- 在主库使用gs_basebackup工具重新生成一个完整的备库数据目录：'gs_basebackup -D /tmp/new_standby_data -h primary_ip -p 5432 -U repl_user'。
- 停止原备库进程：'gs_ctl stop -D /gaussdb/data'。
- 用新的数据目录替换损坏的旧数据目录。
- 配置新的recovery.conf（或postgresql.auto.conf中的primary_conninfo等参数），启动新的备库进程：'gs_ctl start -D /gaussdb/data'。
- 观察主备复制状态，确认延迟消失，同步恢复正常。
