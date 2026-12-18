---
title: "macOS 上 Mountee 将 NTFS 卷显示为 Untitled 且可用空间为 0 B"
stack: "common"
platform: []
versions: ["macOS 27.2.1 (26B131)", "Mountee 0.3.2", "NTFSTool 5.0.6"]
tags: ["macos", "ntfs", "fskit", "mountee", "ntfstool", "sqlite", "wal"]
project: "日语学习"
status: workaround
date: "2026-12-19"
---

## 现象

Apple Silicon Mac 通过 USB 连接 NTFS 外接盘。系统自带驱动能读文件，但卷为只读。启用 Mountee 0.3.2 并重新挂载后，系统显示可写，却同时出现以下现象。

- 卷名变成 `Untitled`，原挂载路径失效。
- `df -h` 显示已用和可用空间均为 `0Bi`、使用率为 `100%`。`diskutil info` 显示 `Volume Free Space: 0 B`。
- 根目录可见 `$MFTMirr`、`$Bitmap`、`$Boot` 等 NTFS 内部文件。

遇到这组现象先停止写入。不要根据容量显示判断磁盘已满、格式化分区或删除内部文件。

## 原因

在同一分区上停用 Mountee，换回系统驱动只读挂载后，原卷名、可用空间和目录显示均恢复，已有数据库与备份逐字节一致。换用 NTFSTool 后也能正确读取容量。由此可将问题定位到本次 Mountee 挂载下的卷信息和目录显示异常。具体触发条件尚未确认。

排查时应区分硬盘写保护和卷的挂载方式。`Media Read-Only: No` 与 `Volume Read-Only: Yes` 可以同时出现。使用 FSKit 时，`diskutil info` 的文件系统类型有时显示为 `MS-DOS`，应结合 `mount`、驱动界面和实际读写结果判断。

## 解决方案

1. 关闭占用外接盘的应用和本地服务。备份重要数据到其他盘，确认备份可读。记录目标分区、卷名、容量及已知文件的校验值。重新插拔后设备编号可能变化。
2. 安全卸载受影响的卷。在「系统设置 → 通用 → 登录项与扩展 → 按类别 → 文件系统扩展」中关闭 MounteeFSKit。用系统驱动只读重新挂载，核对原卷名、可用空间和已知文件。若仍异常，停止操作，先排查磁盘状态。
3. 从 Mac App Store 安装免费版 NTFSTool，在同一设置页启用 NTFSTool。保持其他第三方 NTFS 扩展关闭。启用扩展后，已挂载的卷可能仍沿用旧驱动。
4. 在磁盘工具中卸载并重新挂载目标卷，或安全推出后重新插入。本次重新挂载即可生效。若驱动提示 Windows 休眠、快速启动或文件系统异常，不要强制写入。
5. 用以下只读命令核对挂载点和容量。把示例中的卷名替换为实际名称。

```sh
volume="/Volumes/卷名"
mount | grep -F " on $volume ("
diskutil info "$volume"
df -h "$volume"
```

本次 `mount` 显示 `ntfstool`，没有 `read-only`，驱动界面显示「可读写」。另建临时文件写入、改名、读回，再次卸载并挂载后比对内容，确认一致再清理测试文件。

使用 SQLite 的应用还应以数据库副本测试 WAL 事务提交、跨进程写锁、检查点、关闭重开和 `PRAGMA integrity_check`。本次均通过，原库校验值未变。这些测试不覆盖突然断电或拔盘时的数据一致性。

## 相关链接

- [Mountee 同版本的相同症状报告 #4](https://github.com/alvarolorentedev/mountee/issues/4)
- [NTFSTool 免费版（Mac App Store）](https://apps.apple.com/app/id1510209857)
- [NTFSTool 扩展启用、重新插拔与只读保护说明](https://github.com/ntfstool/ntfstool/blob/master/README-CN.md)
