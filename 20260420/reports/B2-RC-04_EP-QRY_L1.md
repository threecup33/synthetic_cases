# 存储过程死循环导致应用查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `1000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 应用程序调用了一个包含逻辑错误的存储过程，该过程内部存在死循环（例如，WHILE循环的退出条件永远无法满足），导致执行该存储过程的会话持续消耗CPU，但无法返回结果，状态一直为‘active’且无进展。
- **OB-005** → **OB-004**: 由于存储过程陷入死循环，无法完成执行，客户端连接等待超时（例如，应用侧设置的statement_timeout或socket timeout），从应用视角观察到的现象就是查询响应时间异常升高直至超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，称某个核心业务接口响应时间从正常的200ms飙升至30秒以上，并最终超时。告警显示多个应用实例均出现此问题，指向同一个数据库查询。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体负载和等待事件。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query, query_start, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 5;"
```

**关键发现**: 发现一个会话（pid=12345）的查询状态为‘active’，且已持续运行超过5分钟。其执行的SQL为 `SELECT process_batch_data(1000);`，这是一个自定义存储过程调用。等待事件视图未显示明显的锁等待或I/O等待。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01：检查锁等待，`SELECT * FROM pg_locks WHERE pid=12345;` 显示该会话未持有或等待任何行锁或对象锁。, B2-RC-02：检查系统I/O，`iostat -x 1` 显示磁盘I/O等待率（await）正常，且该会话的等待事件并非I/O相关。

### 根因确认 [T+15m]

聚焦于长时间运行的存储过程 `process_batch_data`。DBA检查其定义并尝试分析执行逻辑。

**确认根因**: B2-RC-04
**证据**: 1. 使用 `\sf process_batch_data` 查看存储过程源码，发现其中有一个 `WHILE` 循环，循环变量 `v_counter` 的递增逻辑存在错误（`v_counter := v_counter - 1` 误写为 `v_counter := v_counter - 1`？此处应为笔误，实际应为 `v_counter := v_counter + 1` 或其他错误导致退出条件 `v_counter <= p_max_id` 永远为假）。
2. 通过 `top -p 12345` 观察，发现该会话对应的 `gaussdb` 进程CPU使用率持续接近100%，符合死循环特征。
3. 与开发人员确认，该存储过程在测试环境未覆盖大ID范围的情况，导致逻辑缺陷未被发现。

### 修复措施

终止异常会话并修复存储过程逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(12345);` 终止陷入死循环的会话，立即释放CPU资源。
- 通知开发团队修复 `process_batch_data` 存储过程中的循环逻辑错误，并增加必要的安全边界检查（如循环次数上限）。
- 在测试环境补充针对边界条件的测试用例。
- 建议对关键存储过程增加执行超时控制，例如在过程内部使用 `SELECT statement_timestamp() - start_time > interval '10s'` 进行判断并主动退出。
