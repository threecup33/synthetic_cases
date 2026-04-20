# 文件系统损坏导致主DN进程崩溃引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-07** → **OB-056**: DN主节点所在服务器的文件系统（如ext4）因异常断电等原因发生损坏，且未执行fsck修复。当DN进程尝试读取或写入损坏的文件系统区域时，会因I/O错误而触发SIGBUS或SIGSEGV信号，导致进程崩溃退出。
- **OB-056** → **OB-004**: 主DN进程异常退出后，集群管理组件（CM）会触发主备切换流程。在备DN提升为新主并完成数据恢复、服务完全就绪之前，集群处于短暂的不可用或降级状态。在此期间，客户端发起的查询请求要么被拒绝，要么因等待新主节点启动而长时间阻塞，导致整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务系统的数据库查询响应时间（P99）从正常的50ms内飙升至超过10秒，大量前端请求超时，用户投诉激增。通过gsql连接数据库执行简单查询（如 SELECT 1;）也出现明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查数据库集群状态和活动会话。

**观察到的现象**: OB-043, OB-005

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND now() - query_start > interval '5 seconds';"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: cm_ctl query显示集群状态为“Degraded”（降级）。进一步查看发现主DN（node1）状态为“Down”，备DN（node2）状态为“Primary”，表明发生了主备切换。pg_stat_activity中显示大量查询处于“idle in transaction”或“active”但长时间无进展的状态。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-07
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：通过ping和ssh测试，各节点间网络连通性正常，CM节点间心跳通信无异常，排除网络问题。, A1-RC-03 (存储介质硬件故障)：登录原主节点node1，检查磁盘SMART信息（smartctl -a /dev/sdb）未报告严重错误或预失败。初步排除磁盘物理硬件故障。

### 根因确认 [T+25m]

深入排查原主节点node1上DN进程退出的原因。

**确认根因**: A1-RC-07
**证据**: 1. 检查原主DN日志（/gaussdb/data/db1/pg_log/postgresql-*.log），发现大量类似 'PANIC: could not read block 8192 in file "base/16384/123456.1": read only 0 of 8192 bytes' 和 'FATAL:  terminating connection due to unexpected postmaster exit' 的错误，表明数据库进程在读取数据文件时遇到了I/O错误。
2. 尝试在node1上手动启动原DN进程失败（gs_ctl start -D /gaussdb/data/db1 -Z datanode），报错同样指向数据文件读取失败。
3. 检查操作系统日志（/var/log/messages），发现更早时间有内核报错：'EXT4-fs error (device sdb1): ext4_find_entry: reading directory lblock 0' 和 'Buffer I/O error on device sdb1'。这明确指示文件系统（ext4）存在损坏。
4. 询问系统管理员得知，node1服务器在前一天夜间有过非正常断电，但重启后未对数据盘（/dev/sdb1）执行文件系统检查（fsck）。综合以上证据，根因为文件系统损坏导致DN进程无法正常访问数据文件而崩溃。

### 修复措施

修复文件系统并重建故障节点。

**修复操作**:

- 1. 确保业务已由新主节点（node2）正常服务。
- 2. 将故障节点node1从集群中隔离：`cm_ctl set --mode agent --node-id 1 --key agent_backup_ip --value ""` 并停止其CM Agent。
- 3. 在node1上卸载（umount）损坏的文件系统 `/gaussdb/data`。
- 4. 对 `/dev/sdb1` 执行强制文件系统检查与修复：`fsck -y /dev/sdb1`。
- 5. 重新挂载文件系统，并使用 `gs_basebackup -h node2 -p 15400 -D /gaussdb/data/db1 -Fp -Xs -v` 从当前主节点node2进行全量备份，以重建node1上的数据目录。
- 6. 重新将node1加入集群作为备DN，并启动其CM Agent及DN进程。
- 7. 验证集群状态恢复为“Normal”，并监控业务查询响应时间恢复正常。
- 8. 制定运维规范，要求服务器异常重启后必须对数据库所在文件系统执行fsck检查。
