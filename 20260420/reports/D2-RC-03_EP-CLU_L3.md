# 分布式GaussDB集群因XID即将耗尽触发紧急VACUUM失败导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_freeze_max_age` = `2000000000`
  - `vacuum_freeze_min_age` = `50000000`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于长期未执行VACUUM FREEZE，数据库中的事务ID（XID）持续增长，导致最老事务年龄（oldestXid）接近或达到20亿的wraparound危险阈值（autovacuum_freeze_max_age）。
- **OB-049** → **OB-056**: 当XID age达到危险阈值时，数据库会进入紧急模式，强制启动一个autovacuum进程来执行FREEZE操作。如果此时数据库负载极高或存在长时间持有锁的事务，该强制autovacuum进程可能因无法获取必要的锁而失败，导致数据库主进程（gaussdb）为防止数据损坏而主动退出。
- **OB-056** → **OB-040**: 主DN进程异常退出后，集群管理器（CM）通过心跳检测机制（如gs_ctl query）发现该DN进程已不存在，CM日志记录DN状态为Down。
- **OB-040** → **OB-045**: 在分布式集群中，主DN下线触发CM启动选主流程。但由于备DN之前也因高负载或同步延迟问题，健康检查未通过，导致备DN拒绝接管（OB-055的潜在原因），选主流程超时失败，集群进入无主状态。
- **OB-045** → **OB-041**: 集群处于无主状态，意味着没有可用的主DN来服务写请求和协调读请求。CN节点无法连接到有效的主DN，导致所有业务SQL请求失败，集群整体对外表现为不可用。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-056
- 排除证据: DBA首先怀疑硬件或存储故障。检查操作系统日志（/var/log/messages）和磁盘SMART信息，未发现硬件错误告警。使用gs_check工具检查集群状态，也未报告存储异常。最关键的是，尝试手动启动故障DN进程（gs_ctl start -D /path/to/data），进程可以短暂启动，但在尝试连接并读取pg_control或系统表时，日志中并未出现‘checksum verification failed’或‘invalid page header’等典型的数据页损坏错误，而是反复出现‘database must be vacuumed before xid wrap’的警告，随后进程退出。这排除了数据页损坏的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发严重告警，显示业务核心集群状态为‘不可用’。所有应用连接失败，报错‘FATAL: the database system is not accepting connections’。通过CM管理界面查看，集群状态显示为‘Unavailable’。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录运维平台，使用cm_ctl查询集群详细状态。发现一个主DN（dn_6001）状态为‘Down’，其对应的备DN状态为‘Normal’但显示‘Need repair’。尝试通过gsql连接该主DN端口被拒绝。检查CM日志（/var/log/cm/cm_agent-*.log），发现大量关于dn_6001心跳超时和下线的记录。

**观察到的现象**: OB-040, OB-045

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gsql -p 25308 -d postgres -c "select 1;"
```

```sql
tail -100 /var/log/cm/cm_agent-2024-11-01.log | grep -E '(dn_6001|down|fault)'
```

**关键发现**: cm_ctl显示集群状态异常，主DN下线。CM日志确认CM检测到DN下线。

**考虑的假设**: D2-RC-01, A1-RC-03
**排除的假设**: A1-RC-03 (通过初步检查，其他DN节点正常，网络连通性测试通过，暂排除集群级网络或存储硬件故障)

### 排查过程 [T+20m]

DBA登录故障DN所在主机，检查GaussDB进程和日志。发现gaussdb进程不存在。查看该DN的pg_log日志，发现关键错误信息。同时，为了排除数据损坏的可能性，尝试手动启动DN并检查系统日志。

**观察到的现象**: OB-056, OB-049

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -50 /data/gaussdb/data/dn1/pg_log/postgresql-2024-11-01_*.log
```

```sql
gs_ctl start -D /data/gaussdb/data/dn1 -M pending 2>&1 | head -20
```

```sql
grep -i 'error\|fail\|corrupt\|checksum' /var/log/messages
```

```sql
gs_check -i CheckClusterState
```

**关键发现**: DN日志在崩溃前最后几条显示‘WARNING: database "mydb" must be vacuumed within 177955986 transactions’和‘HINT: To avoid a database shutdown, execute a database-wide VACUUM in that database.’。随后日志记录‘FATAL: the database system is not accepting connections’和进程终止。手动启动时同样提示需要VACUUM。操作系统日志无硬件错误。gs_check未报告存储异常。

**考虑的假设**: D2-RC-01
**排除的假设**: D2-RC-01 (证据见red_herrings部分)

### 根因确认 [T+35m]

基于日志中的明确警告，DBA确认是XID wraparound问题。进一步查询系统表，确认事务年龄。发现由于业务存在大量小事务且历史数据清理策略激进（禁用autovacuum），导致事务ID消耗过快，并且长时间未触发有效的FREEZE操作。

**执行的命令**:

```sql
gsql -p 25308 -d mydb -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY age(datfrozenxid) DESC LIMIT 5;"
```

```sql
gsql -p 25308 -d mydb -c "SELECT schemaname, relname, age(relfrozenxid) as xid_age, pg_size_pretty(pg_total_relation_size(relid)) FROM pg_catalog.pg_class c JOIN pg_catalog.pg_stat_all_tables t ON c.oid = t.relid WHERE age(relfrozenxid) > 1500000000 ORDER BY xid_age DESC LIMIT 10;"
```

```sql
gsql -p 25308 -d mydb -c "show autovacuum_freeze_max_age;"
```

**确认根因**: D2-RC-03
**证据**: 1. 数据库‘mydb’的datfrozenxid年龄（age）已超过19亿，极度接近autovacuum_freeze_max_age（20亿）的强制冻结阈值。2. 多个核心业务表的relfrozenxid年龄同样极高。3. 日志明确显示数据库因需要紧急VACUUM而拒绝连接并导致进程关闭。综合判断，根本原因是XID即将耗尽，而数据库未能及时自动处理（可能因autovacuum被并发事务阻塞或配置不当），最终触发保护机制使DN进程退出，进而引发集群故障。

### 修复措施

1. 紧急处理：由于主DN无法正常启动，在评估数据一致性风险后，决定通过CM强制将状态健康的备DN提升为新主（需确保备DN数据同步完整）。使用cm_ctl进行主备切换。2. 修复根本问题：切换成功后，立即在新的主DN上以单用户模式执行VACUUM FREEZE操作。3. 优化配置：调整autovacuum相关参数（如降低autovacuum_freeze_max_age，增加autovacuum_work_mem），并设置监控告警，对事务年龄进行持续监控。4. 清理历史数据：制定并执行业务数据归档策略，减少无效事务ID占用。

**修复操作**:

- cm_ctl switchover -n <node_id> -D /path/to/standby_data
- gs_ctl start -D /path/to/new_primary -M immediate
- gsql --single -d mydb postgres -c "VACUUM FREEZE;"
- gs_guc reload -D /path/to/data -c "autovacuum_freeze_max_age=1500000000"
- 部署脚本定期监控：SELECT datname, age(datfrozenxid) FROM pg_database;
