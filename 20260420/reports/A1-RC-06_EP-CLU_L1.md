# DN内存配置超限导致集群启动失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-06_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-06 — shared_buffers与work_mem静态配置超物理内存上限 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `shared_buffers` = `8GB`
  - `work_mem` = `256MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-06 | RC | shared_buffers与work_mem静态配置超物理内存上限 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-06** → **OB-056**: 数据库启动时，根据postgresql.conf加载shared_buffers和work_mem等内存参数。当shared_buffers（8GB）与work_mem（256MB）等静态配置总和超过物理内存（10GB）时，DN进程在分配内存池时因无法获得足够的连续物理内存而启动失败，进程异常退出。
- **OB-056** → **OB-041**: 在分布式部署中，多数派DN（例如3个中的2个）因相同的内存配置问题而启动失败。集群管理器（CM）检测到多数派DN下线，无法满足数据副本的多数派存活要求，导致整个集群进入不可用状态，无法提供读写服务。

## 诊断过程

### 告警触发 [T+0m]

收到监控告警，显示GaussDB集群状态为不可用。通过gs_om工具查看集群状态，确认集群无法提供任何服务。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群管理器状态，发现多数DN节点状态异常。然后登录到各个DN节点检查数据库进程和日志。

**观察到的现象**: OB-056, OB-040

**执行的命令**:

```sql
gs_om -t status --detail
```

```sql
cm_ctl query -Cvd
```

```sql
ps -ef | grep gaussdb
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: 1. `gs_om`显示集群状态为`Unavailable`。2. `cm_ctl`显示DN1和DN2状态为`Down`，DN3状态为`Unknown`。3. 在DN1和DN2节点上未找到gaussdb主进程。4. DN1的启动日志显示错误信息：`FATAL:  could not map anonymous shared memory: Cannot allocate memory` 以及 `HINT:  This error usually means that PostgreSQL's request for a shared memory segment exceeded available memory or swap space, or exceeded your kernel's SHMALL limit.`

**考虑的假设**: A1-RC-03, A1-RC-04, A1-RC-06
**排除的假设**: A1-RC-03：检查磁盘SMART状态和`dmesg`日志，未发现硬件I/O错误或坏块报告。, A1-RC-04：尝试以单节点模式启动数据库（`gaussdb --single -D /gaussdb/data/dn1 postgres`）进行基础恢复检查，同样在内存分配阶段失败，排除了单纯数据文件损坏的可能。

### 根因确认 [T+20m]

聚焦于内存分配失败的错误信息。检查DN节点的物理内存、数据库内存参数配置，并进行计算验证。

**确认根因**: A1-RC-06
**证据**: 1. 执行`free -g`确认DN服务器物理内存为10GB。2. 检查DN数据目录下的`postgresql.conf`：`shared_buffers = 8GB`, `work_mem = 256MB`。3. 进行理论计算：仅`shared_buffers`就占用了80%的物理内存。数据库运行还需要为`wal_buffers`、`maintenance_work_mem`以及每个连接（`max_connections=1000`）的私有内存（如`work_mem`）预留空间。静态配置总和远超10GB物理内存上限，导致进程启动时内存分配失败。4. 对比三个DN节点的配置文件，发现配置一致，因此全部启动失败。

### 修复措施

调整内存参数至合理范围，确保静态配置总和小于物理内存，并重启集群。

**修复操作**:

- 1. 备份原配置文件。
- 2. 将`shared_buffers`修改为`4GB`，`work_mem`修改为`64MB`。根据经验公式和业务负载重新评估其他内存参数。
- 3. 使用`gs_om -t stop`和`gs_om -t start`重启整个集群。
- 4. 重启后使用`gs_om -t status`确认集群状态恢复为`Normal`。
- 5. 将修改后的配置同步到所有节点，并更新配置管理基线。
