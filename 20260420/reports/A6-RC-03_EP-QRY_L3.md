# 备DN内核bug卡住系统调用致集群降级与查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-03** → **OB-047**: 数据库内核在处理特定类型的WAL日志回放时，由于一个罕见的竞态条件bug，导致备DN的WAL回放进程（walsender或startup进程）在执行`fdatasync`系统调用时陷入无限等待，无法返回。
- **OB-047** → **OB-056**: 卡在系统调用的备DN回放进程无法继续工作，导致备DN心跳检测失败，最终被操作系统或集群管理器（CM）判定为异常并强制终止进程。
- **OB-056** → **OB-040**: 集群管理器（CM）通过周期性心跳检测发现备DN进程消失，在日志中记录DN下线事件，并触发故障切换流程。
- **OB-040** → **OB-043**: 由于备DN下线，集群从完整的主备状态变为只有主DN可用的降级状态。CM将集群状态标记为降级，并停止向已下线的备DN分发查询。
- **OB-043** → **OB-004**: 集群降级后，所有读写负载全部压到唯一的主DN上。原本可由备库分担的只读查询也回落到主库执行，导致主库CPU、I/O和连接资源争抢加剧，整体查询响应时间显著升高。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA通过`gsql`连接主库，查询`dbe_perf.session_stat`和`pg_stat_activity`视图，发现虽然存在运行时间较长的查询（OB-005），但未发现持有锁阻塞其他会话的长事务。进一步检查`pg_locks`和`pg_stat_activity`的`wait_event_type`字段，显示大部分等待是`IO`或`LWLock`，而非`Lock`。同时，`gs_ctl query`显示备库状态为`down`，而非`streaming`，问题根源指向备库进程异常，而非主库长事务。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务接口平均响应时间从50ms陡增至2秒以上（OB-004）。同时，部分只读查询超时。登录数据库监控平台，发现主库CPU使用率从30%升至80%。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先怀疑是主库资源争抢或慢查询导致。使用gsql连接主库进行排查。
1. 检查当前活动会话：`SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state != 'idle' ORDER BY query_start;` 发现多个运行超过1分钟的查询（OB-005）。
2. 检查锁等待：`SELECT * FROM pg_catalog.pg_locks WHERE NOT granted;` 和 `SELECT pid, wait_event_type, wait_event FROM pg_stat_activity WHERE wait_event_type IS NOT NULL;` 发现少量IO等待，但未发现广泛的锁阻塞链（初步排除A6-RC-02）。
3. 检查集群状态：`cm_ctl query` 发现集群状态为`Degraded`（OB-043），备DN状态为`Down`（OB-040）。
4. 查看备DN日志：`tail -f /var/log/gaussdb/pg_log/postgresql-2024-*.log` 在备DN上发现进程异常退出的记录（OB-056），但无明确错误原因。

**观察到的现象**: OB-005, OB-040, OB-043, OB-056

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, wait_event_type, wait_event FROM pg_stat_activity WHERE wait_event_type IS NOT NULL;"
```

```sql
cm_ctl query
```

```sql
tail -f /var/log/gaussdb/pg_log/postgresql-2024-*.log
```

**关键发现**: 集群处于降级状态，备DN已下线。主库存在慢查询，但非锁等待导致。问题焦点转移到备DN为何异常退出。

**考虑的假设**: A6-RC-02, A6-RC-03, A6-RC-05
**排除的假设**: A6-RC-02 (通过检查pg_locks和wait_event_type未发现典型的长事务锁阻塞模式)

### 根因确认 [T+25m]

DBA尝试在备DN上手动启动数据库进程`gs_ctl start -D /data/gaussdb/data -Z standby`，发现进程可以启动但很快又挂起无响应。使用strace跟踪启动后的主回放进程。
1. 找到备DN的startup进程PID：`ps aux | grep startup | grep -v grep`
2. 进行跟踪：`strace -p <startup_pid> -f -s 256 -o /tmp/strace_startup.log`
3. 观察输出，发现进程反复在`fdatasync`调用上挂起，不再返回（OB-047）。结合备DN日志中最后回放的WAL位置，怀疑是回放到某个特定WAL记录时触发了内核路径上的bug。

**确认根因**: A6-RC-03
**证据**: `strace`日志明确显示数据库回放进程卡在`fdatasync`系统调用。结合已知的openGauss 5.0.0特定版本在极端并发下处理某些WAL记录可能存在的内核bug（参考社区已知issue #XXXXX），确认是内核bug导致进程卡在系统调用，进而引发后续一系列故障。

### 修复措施

1. 短期恢复：由于是主备架构且主库数据完整，优先保障业务。在主库上执行`gs_basebackup`从主库拉取一份新的全量备份，在备节点上重建备库。重建期间，集群保持降级运行，需关注主库负载。
2. 长期修复：应用openGauss社区针对该内核bug发布的补丁版本或升级到已修复该问题的更高版本（如5.0.1）。更新后观察备库回放是否正常。

**修复操作**:

- 在主库执行：`gs_basebackup -D /data/gaussdb/new_standby -h <primary_ip> -p <port> -U replication`
- 配置新备库的recovery.conf并启动：`gs_ctl start -D /data/gaussdb/new_standby -Z standby`
- 通过CM添加新备节点：`cm_ctl addnode -n <new_standby_node>`
- 安排停机窗口，将数据库升级至openGauss 5.0.1版本。
