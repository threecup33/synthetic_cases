# 静默数据损坏导致备份链失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-04_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-04 — 存储层静默错误（silent corruption） |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `data_checksums` = `on`
  - `archive_mode` = `on`
  - `archive_command` = `'cp %p /backup/wal_archive/%f'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-04 | RC | 存储层静默错误（silent corruption） | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-04** → **OB-048**: 存储层（如磁盘、RAID卡、文件系统）发生静默错误，导致数据页在写入后或读取时内容发生改变，与写入时计算的checksum值不匹配，触发数据库内部的checksum校验失败。
- **OB-048** → **OB-053**: 当gs_basebackup进行物理备份，读取到checksum校验失败的数据页时，备份进程会因无法安全复制该损坏页而提前终止，导致生成的备份文件不完整，大小远小于预期。
- **OB-053** → **OB-037**: 由于备份文件不完整，后续的归档脚本（例如将备份文件压缩并传输到远程存储）在检查备份文件完整性或处理时失败，表现为归档命令执行失败。
- **OB-037** → **OB-051**: 归档命令失败导致旧的备份文件未被清理或转移，备份目标目录（本地暂存目录）被不完整的备份文件占用，可用空间持续减少，最终低于备份所需空间阈值。
- **OB-051** → **OB-050**: 当备份脚本再次启动gs_basebackup时，进程检测到目标路径剩余空间不足，无法写入新的备份文件，因此以非0退出码（如错误码28）失败退出。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-048
- 排除证据: DBA检查了操作系统日志（/var/log/messages）和磁盘SMART状态（smartctl -a /dev/sdX），未发现任何硬件错误、坏道或I/O超时告警。同时，使用dd命令对磁盘进行全盘读写测试，未复现错误。这表明数据页损坏并非由可被操作系统或硬件监控捕获的显性硬件故障引起，指向了更隐蔽的静默错误。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时备份任务告警，邮件通知备份脚本执行失败，返回码为1。登录备份服务器查看备份日志，发现gs_basebackup命令执行失败。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

首先检查备份目标目录空间和权限。发现备份目录空间使用率高达98%。检查备份脚本日志，发现前一天的归档步骤（压缩并上传到对象存储）失败，导致本地暂存了大量历史备份文件。同时，当天gs_basebackup生成的备份文件大小异常，仅有几百MB，而正常全备应超过100GB。

**观察到的现象**: OB-051, OB-053, OB-037

**执行的命令**:

```sql
df -h /backup
```

```sql
ls -lh /backup/full_backup_$(date +%Y%m%d).tar.gz
```

```sql
tail -100 /var/log/backup.log
```

**关键发现**: 备份目录空间不足，且当天生成的备份文件过小。归档日志显示‘gzip: stdin: unexpected end of file’错误。

**考虑的假设**: D2-RC-01, C3-RC-04
**排除的假设**: C3-RC-04 (备份文件未定期清理) 被部分排除，因为空间不足的直接原因是归档失败，而非单纯的清理策略问题。

### 根因确认 [T+45m]

怀疑备份文件本身有问题。直接在主库上手动执行gs_basebackup，并观察详细输出。命令很快失败，并输出了关键错误信息，指向某个具体的数据文件页面校验和失败。随后连接到数据库，查询系统视图确认损坏情况。同时，为了区分是静默错误还是显性硬件故障，进行了硬件层面的检查。

**执行的命令**:

```sql
gs_basebackup -D /tmp/test_backup -h primary_host -p 5432 -v
```

```sql
gsql -h primary_host -p 5432 -c "SELECT * FROM pg_catalog.pg_verify_checksums(false);"
```

```sql
smartctl -a /dev/mapper/opengauss_data
```

```sql
grep -i error /var/log/messages
```

**确认根因**: D2-RC-04
**证据**: 1. gs_basebackup命令详细输出显示：‘WARNING: invalid page in block XXX of relation base/16384/12345’，随后进程退出。2. pg_verify_checksums函数返回具体损坏的数据页位置。3. 操作系统日志和磁盘SMART信息完全正常，无任何硬件告警。结合1和3，确认是存储层静默错误导致数据页在未被察觉的情况下损坏，进而破坏了备份进程。

### 修复措施

由于是主备环境且损坏范围较小（仅个别非关键表的数据页），采取以下步骤：1. 从健康的备库获取损坏数据页对应的正确数据。2. 在主库上使用gs_dump导出受影响表的逻辑数据。3. 在主库上truncate损坏表，关闭相关业务连接。4. 使用gs_restore将正确数据导入。5. 修复后，立即执行一次成功的全量备份。6. 考虑加强存储系统的巡检和启用更高级别的数据完整性保护（如ZFS文件系统）。

**修复操作**:

- 在备库查询损坏数据页对应的行并记录
- gs_dump -h standby_host -t corrupted_table dbname > /tmp/repair.sql
- 在主机上gsql执行 TRUNCATE corrupted_table;
- gs_restore -h primary_host -d dbname /tmp/repair.sql
- 清理备份目录后重新执行备份脚本
