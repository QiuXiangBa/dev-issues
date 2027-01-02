---
title: "macOS 在 4T NTFS 外接盘上独占改名失败（RENAME_EXCL，Errno 45）"
stack: "common"
platform: []
versions: ["macOS 27.2.1 (26B131) arm64", "NTFSTool 5.0.6", "Python 3.9.6"]
tags: ["macos", "ntfs", "ntfstool", "renamex-np", "rename-excl", "enotsup", "file-transfer"]
project: "日语学习"
status: workaround
date: "2027-01-02"
---

## 现象

复制程序先把文件或整个目录写到临时名称，核对内容后再用 `renamex_np(..., RENAME_EXCL)` 改为正式名称，以防覆盖已有交付物。内置盘测试通过。在由 NTFSTool 挂载的 4T NTFS 外接盘上，单文件和目录都能写入，但即使目标名空闲，最后一步仍返回以下错误。

```text
[Errno 45] Operation not supported
```

复现时在每个待测卷内分别建独立的临时目录，让源和目标位于同一目录，目标名尚不存在。分别对小文件和非空子目录测试独占改名。记录系统调用返回值及失败时的 `errno`，避免混入跨卷移动或目标重名的影响。

## 原因

macOS 对独占改名的支持取决于挂载卷的能力（`VOL_CAP_INT_RENAME_EXCL`）。本次外接卷返回 `ENOTSUP`（45），说明当前挂载方式不支持该操作。目标重名在支持独占改名的卷上应返回 `EEXIST`。卷可写、能创建文件或在内置盘测试成功，都不能证明目标卷支持这个标志。

结论仅适用于本次测试的卷和驱动组合，不能推断其他 NTFS 驱动也会失败。

## 解决方案

交接双方约定使用同级的 `文件名_传输中` 标记表示副本尚未就绪。已知不支持独占改名的卷直接采用下列流程。

1. 用 `open(marker, "xb")` 独占创建标记，写入本次传输的随机标识并记录文件身份。发现已有标记或目标时停止，保留现场。
2. 普通文件用 `open(target, "xb")`，目录用 `Path.mkdir(exist_ok=False)`，子项逐一独占创建。即使两次检查之间有人抢先创建同名项，也不会覆盖。不要用“先检查名称，再普通改名”代替独占操作。
3. 分块复制，写完执行 `flush()` 和 `os.fsync()`。重新读取副本，按相对路径比对目录项及文件 SHA-256，再复查源文件清单和元数据，确认复制期间没有变化。
4. 校验通过且标记仍属于本次传输时，才移除标记并通知接收端。中断、校验失败或标记异常时，保留原件和未完成副本，排查后再处理。

**限制**　正式名称在写入期间已可见。接收端须等校验成功通知和标记消失后再读。此方案能防覆盖，无法提供原子发布。若读取方无法遵守这一约定，应改用已验证支持独占改名的卷。

**验证**　在该 4T 卷的隔离临时目录中，单文件与多层目录均复制成功、重新读取校验一致，重复交接和直接独占创建均拒绝覆盖。另在本机临时目录模拟中断，确认标记保留，后续交接被拦截。未测试跨机断线恢复。

## 相关链接

- macOS 本机手册 `man 2 rename` 和 `man 2 getattrlist`，检索 `RENAME_EXCL` 及 `VOL_CAP_INT_RENAME_EXCL`。
- [Python 3.9 内置 open 的独占创建模式](https://docs.python.org/zh-cn/3.9/library/functions.html#open)
- [Python 3.9 的 Path.mkdir](https://docs.python.org/zh-cn/3.9/library/pathlib.html#pathlib.Path.mkdir)
