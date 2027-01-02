---
title: "macOS 自启动时 LaunchAgent 写入外接盘报 Operation not permitted"
stack: "common"
platform: []
versions: ["macOS 27.2.1 (26B131)", "NTFSTool 5.0.6", "Python 3.9.6 / SQLite 3.54.0", "Python 3.12.16 / SQLite 3.55.0"]
tags: ["macos", "launchagent", "launchd", "external-drive", "permissions", "ntfs", "ntfstool", "python", "sqlite", "wal"]
project: "日语学习"
status: workaround
date: "2026-12-23"
---

## 现象

本地服务把 SQLite 数据库放在 NTFS 外接盘上。重启后服务没有运行，浏览器报 `ERR_CONNECTION_REFUSED`，外接盘由系统只读挂载。

用 NTFSTool 恢复读写后，在配置登录自启动时发现第二个问题。同一用户在终端运行启动检查能够通过，改由用户级 LaunchAgent 启动却在创建临时目录时退出。

```text
tempfile.TemporaryDirectory → os.mkdir
PermissionError: [Errno 1] Operation not permitted
```

另有一个容易混淆的现象。用系统 Python 首次以 `mode=ro` 打开只有主文件的 WAL 数据库副本时，首次查询报 `sqlite3.OperationalError: unable to open database file`。

## 原因

LaunchAgent 在创建目录时就已失败，尚未执行 SQL。将启动检查从系统 Python 切换到服务原本使用的 Python 运行环境后，后台写入和服务启动均恢复。尚未定位拒绝访问的具体权限策略，不能仅凭这条错误断定需要完全磁盘访问权限。

SQLite 报错可以在内盘和外盘的相同副本上分别复现。Python 3.9.6 搭配 SQLite 3.54.0 首次只读查询失败，先用 `mode=rw` 打开同一副本后再只读查询成功。Python 3.12.16 搭配 SQLite 3.55.0 首次只读查询就成功。该结果只覆盖这两套实测环境。

## 解决方案

1. **先核对挂载。** 将启动脚本和日志放在内盘。在用户级 LaunchAgent 配置 `RunAtLoad` 和 `StartOnMount`，兼顾登录和稍后插盘。先启动 NTFSTool，再用 `diskutil info -plist` 核对目标分区的 `DiskUUID`、`MountPoint`、`WritableMedia` 和 `WritableVolume`，用 `mount` 确认实际驱动。此次切换驱动时 `VolumeUUID` 改变，`DiskUUID` 保持一致。若目标分区仍由系统只读挂载，确认无占用后再尝试一次普通卸载和重新挂载。遇到写保护、占用或路径冲突就停止。
2. **用登录项自身做写入测试。** 在 `StandardErrorPath` 和启动日志中保留失败阶段、解释器路径和异常。在目标数据目录创建一次性临时目录，写入独立测试库，开启 WAL、提交一行、关闭重开并读回，最后清理测试目录。若在 `mkdir` 就报错，先比较终端和 LaunchAgent 的运行环境及外接卷访问权限。
3. **固定解释器。** 本次将启动检查和服务统一到已在这台机器上验证可用的 Python 3.12.16。以下为实际配置结构的示例，部署时把两个示例路径换成本机绝对路径。`/usr/bin/env` 只负责执行指定程序，不会授予磁盘权限。

   ```xml
   <key>ProgramArguments</key>
   <array>
     <string>/usr/bin/env</string>
     <string>/opt/example/runtime/bin/python3</string>
     <string>-I</string>
     <string>-B</string>
     <string>-u</string>
     <string>/opt/example/startup.py</string>
   </array>
   ```

4. **最后检查原库。** 确认原库存在且位于目标分区。对本来就需要写入的服务，使用 `mode=rw` 打开已有库，立即执行 `PRAGMA query_only=ON`，再查询预期表。这样路径错误时不会新建空库。SQLite 仍可能创建 WAL 辅助文件，检查业务数据时只执行查询。全部通过后才启动服务，端口已有实例时跳过。

### 验证

用 `plutil -lint` 校验配置，重新加载用户级 LaunchAgent。用 `launchctl print "gui/$(id -u)/$label"` 检查运行状态，其中 `label` 取自配置中的 `Label`。依次核对驱动就绪、临时库写入和重开成功、服务开始监听三条日志，再请求健康接口和已有数据。

本次已实际从 LaunchAgent 启动并读回原有数据，主库文件校验值未变。只读重挂、设备消失和占用分支另做了模拟测试，尚未做整机重启验证。

## 相关链接

- [同库记录 · macOS 上 NTFS 挂载异常的排查及 WAL 测试](2026-12-19-macos-mountee-ntfs-zero-free-space.md)
- 本机手册可用 `man launchd.plist`、`man launchctl` 和 `man diskutil` 查看。
