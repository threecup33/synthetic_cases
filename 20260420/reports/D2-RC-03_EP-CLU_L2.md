# 分布式GaussDB集群因XID回卷紧急处理导致主DN退出，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `vacuum_freeze_warning_age` = `150000000`
  - `vacuum_freeze_min_age` = `200000000`
  - `autovacuum_freeze_max_age` = `200000000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于长期未执行VACUUM FREEZE，数据库中的事务ID（XID）持续增长，导致最老事务的年龄（age）不断逼近或达到事务ID回卷（wraparound）的警告阈值（vacuum_freeze_warning_age）。
- **OB-049** → **OB-056**: 当XID age达到并超过事务ID回卷的危险阈值（vacuum_freeze_min_age）后，数据库为防止数据丢失，会强制进入紧急模式，拒绝所有新事务，并尝试执行紧急VACUUM。如果紧急VACUUM因资源不足或锁冲突无法快速完成，主DN进程会因无法分配新事务ID而主动退出，以防止数据损坏。
- **OB-056** → **OB-041**: 在分布式集群中，主DN进程异常退出后，集群管理器（CM）会检测到该节点下线。由于该DN是数据分片的主节点，其异常退出导致该分片数据不可读写。如果该分片是关键数据分片或集群配置了强一致性要求，CM会判定整个集群进入不可用状态，以保护数据一致性。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到集群状态告警，显示集群状态为“不可用（Unavailable）”。通过gs_om工具查询集群状态，确认集群已进入不可用状态，所有业务连接均被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录CM节点，使用cm_ctl查询集群详细状态。发现其中一个DN分片（dn_6001）状态为“Down”，其备DN状态正常但未自动升主。进一步查看该异常DN的日志文件（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log）。

**观察到的现象**: OB-056

**执行的命令**:

```sql
gs_om -t status --detail
```

```sql
cm_ctl query -Cvd
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log
```

**关键发现**: 日志显示dn_6001进程在退出前打印了大量警告和错误日志，关键词包括“database must be vacuumed within”、“wraparound”、“preventing transaction ID wraparound”。进程最终以FATAL级别错误退出。

**考虑的假设**: A1-RC-04, D2-RC-01
**排除的假设**: A1-RC-04 (DN数据文件损坏)：检查日志未发现数据页checksum失败或文件I/O错误。, D2-RC-01 (硬件故障致数据页损坏)：检查操作系统日志（/var/log/messages）及存储SMART信息，未发现硬件错误报告。

### 根因确认 [T+15m]

在确认非硬件或常规数据损坏后，聚焦于XID wraparound问题。尝试在备DN上通过gsql连接（只读模式），查询问题数据库的XID age情况。

**确认根因**: D2-RC-03
**证据**: 执行查询 `SELECT datname, age(datfrozenxid) FROM pg_catalog.pg_database WHERE datname = '业务库名';`，结果显示age值已超过2亿，远高于autovacuum_freeze_max_age的配置值。同时检查pg_catalog.pg_class表，发现大量表的relfrozenxid age也非常高。结合主DN日志中关于紧急VACUUM和事务ID耗尽的FATAL错误，确认根因为XID age达到回卷危险阈值，触发数据库自我保护机制导致主DN退出。

### 修复措施

首先，通过CM将备DN强制提升为新的主DN（需确认备DN数据同步正常）。然后，在新的主DN上，对问题数据库执行紧急VACUUM FREEZE操作以降低XID age。最后，调整autovacuum相关参数并建立监控，防止问题复发。

**修复操作**:

- cm_ctl switchover -D /path/to/standby_dn_data_dir -R primary
- gsql -d 业务库名 -p 端口 -c "VACUUM FREEZE;"
- gs_guc reload -Z datanode -N all -I all -c "autovacuum_freeze_max_age=180000000"
- 设置监控项定期检查pg_database和pg_class中的XID age
