# 分布式GaussDB集群因XID Wraparound导致DN异常退出及数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `autovacuum_freeze_max_age` = `200000000`
  - `vacuum_freeze_table_age` = `150000000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于长时间未执行vacuum freeze，数据库中最老的事务ID（XID）持续增长，接近或达到理论最大值（2^31），触发XID wraparound防护机制。
- **OB-049** → **OB-056**: 当XID age超过autovacuum_freeze_max_age阈值，系统会强制启动紧急autovacuum来冻结元组。此过程需要大量I/O和CPU，并可能因持有AccessExclusiveLock而阻塞其他操作，导致DN进程负载极高，最终因资源耗尽或内部错误而异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过定期心跳检测DN状态。主DN进程异常退出后，CM无法收到其心跳，连续多次检测失败后，CM判定该DN已下线。
- **OB-040** → **OB-041**: 在分布式部署中，该DN下线导致其负责的数据分片不可访问。由于该分片是多数派或关键数据的一部分，整个集群因数据不完整而进入不可用状态，拒绝所有读写请求。
- **OB-041** → **OB-048**: 在集群不可用状态下，运维人员尝试重启故障DN以恢复服务。在DN启动过程中，数据库会读取数据文件进行恢复和校验。由于之前XID wraparound紧急处理过程中可能产生了不一致的页面或事务状态，导致部分数据页的checksum校验失败，阻止了DN正常启动，并将错误写入日志。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-048
- 排除证据: DBA检查了操作系统日志（/var/log/messages）和磁盘SMART状态（smartctl -a /dev/sdX），未发现硬件错误或告警。同时，对同一存储上的其他数据库文件进行md5sum校验，结果一致，排除了存储介质普遍性损坏的可能。checksum错误仅出现在特定表的特定页面上，与XID wraparound可能影响的元组范围相符，而非随机的物理损坏模式。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示生产集群状态为不可用。同时，数据库巡检脚本报告在DN1的启动日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log）中发现数据页checksum校验失败的错误。

**观察到的现象**: OB-048, OB-041

### 排查过程 [T+15m]

DBA首先通过cm_ctl查询集群状态，确认DN1已下线，集群处于不可用状态。尝试手动启动DN1失败，日志显示在读取某个用户表的数据文件时发生checksum错误。DBA初步怀疑是硬件或存储问题导致的数据页损坏。

**观察到的现象**: OB-040, OB-048

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gs_ctl start -D /data/dn1 -M standby
```

```sql
grep -i 'checksum' $GAUSSLOG/pg_log/dn_6001/postgresql-*.log | tail -20
```

**关键发现**: cm_ctl显示DN1状态为Down。启动日志中包含 'invalid page in block XXX of relation base/XXX/XXX' 和 'page verification failed, calculated checksum XXXX but expected XXXX' 错误。

**考虑的假设**: D2-RC-01
**排除的假设**: 通过检查系统日志和磁盘健康状态，排除了D2-RC-01（硬件故障）。

### 根因确认 [T+45m]

排除硬件问题后，DBA检查DN1下线前的日志。发现其在异常退出前，有大量紧急autovacuum进程运行，且日志中出现关于事务ID即将耗尽（wraparound）的警告。进一步查询系统视图确认XID age状态。

**执行的命令**:

```sql
grep -A5 -B5 'autovacuum.*freeze' $GAUSSLOG/pg_log/dn_6001/postgresql-*.log | head -50
```

```sql
gsql -p 6001 -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;" (在历史监控记录中查找)
```

```sql
gsql -p 6001 -d postgres -c "SELECT schemaname, relname, age(relfrozenxid) FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON c.relnamespace = n.oid WHERE c.relkind = 'r' ORDER BY age(relfrozenxid) DESC LIMIT 10;" (在历史监控记录中查找)
```

**确认根因**: D2-RC-03
**证据**: 历史监控截图显示，在故障发生前一周，多个关键业务表的 `age(relfrozenxid)` 已持续超过 `autovacuum_freeze_max_age`（2亿），但autovacuum进程因未知原因（可能是资源竞争或配置不当）未能及时完成冻结任务。最终XID age逼近20亿的极限，触发强制紧急冻结，导致DN资源耗尽并异常退出。异常退出和随后的强制恢复过程引发了数据页状态不一致，从而在重启时暴露出checksum错误。

### 修复措施

1. 紧急恢复：从备份中恢复受影响的数据页或使用gs_rewind重建备DN。2. 根本解决：调整autovacuum相关参数，降低触发阈值，增加工作进程数，并设置监控告警。3. 对全库执行一次手动vacuum freeze。

**修复操作**:

- 使用gs_basebackup从健康备DN重建故障DN1的数据目录。
- 调整postgresql.conf: `autovacuum_freeze_max_age = 150000000`, `autovacuum_max_workers = 6`, `autovacuum_naptime = 10s`。
- 在业务低峰期，对age最高的数据库执行：`gsql -d mydb -c 'VACUUM FREEZE;'`。
- 部署对 `pg_database` 中 `age(datfrozenxid)` 的定期监控和告警。
