---
title: "Android 37.1 模拟器持续 offline，avdmanager 生成的 target 为 android-0"
stack: "common"
platform: ["android"]
versions: ["Android SDK Command-line Tools 10.0", "Android Emulator 37.1.11.0", "Android 37.1 arm64-v8a 系统镜像 rev 9"]
tags: [android-emulator, avdmanager, adb, apple-silicon, hvf]
project: "android-avd-check"
status: workaround
date: "2026-12-03"
---

## 现象

在 Apple Silicon Mac 上，用 `avdmanager create avd` 为 Android 37.1 的 `google_apis_playstore_ps16k/arm64-v8a` 镜像创建设备。命令成功，但提示工具只能识别 SDK XML v3，实际读到 v4。启动后，`adb devices -l` 持续显示 `offline`，模拟器日志反复出现以下错误。

```text
WARNING | hvf is not enabled on this aarch64 host.
qemu-system-aarch64: qemu_mprotect__osdep: mprotect failed: Permission denied
```

## 原因

在独立目录重新创建 AVD，Command-line Tools 10.0 再次将外层 `<名称>.ini` 的目标写成 `target=android-0`。同一 AVD 的 `config.ini` 却正确指向 `system-images/android-37.1/…`。宿主机运行 `emulator -accel-check` 返回 0，并识别到 Hypervisor.Framework。

保留 `android-0` 冷启动时仍然报错。成功启动的那次同时修正了目标并显式启用硬件加速，尚未单独验证这两项分别对启动结果的影响。

## 解决方案

1. 用实际 AVD 名称替换示例名，核对外层目标和内层镜像路径。

   ```sh
   avd_name='example_api37'
   avd_ini="${ANDROID_AVD_HOME:-${ANDROID_USER_HOME:-$HOME/.android}/avd}/$avd_name.ini"
   avd_dir=$(sed -n 's/^path=//p' "$avd_ini")
   grep '^target=' "$avd_ini"
   grep '^image\.sysdir\.1=' "$avd_dir/config.ini"
   emulator -accel-check
   ```

2. 确认外层为 `android-0`、内层为 `android-37.1`，且宿主机加速检查通过后，关闭该 AVD 并等待模拟器进程退出。在 macOS 上执行以下命令，备份外层文件并修正目标，然后冷启动。

   ```sh
   sed -i.bak 's/^target=android-0$/target=android-37.1/' "$avd_ini"
   emulator -avd "$avd_name" -no-snapshot-load -accel on
   ```

3. 在另一个终端运行 `adb devices -l`，找到该模拟器的序列号。启动完成时，设备状态应为 `device`，`adb -s <序列号> shell getprop sys.boot_completed` 应返回 `1`。本次两项均通过，随后成功安装并启动了 APK。

## 相关链接

- [Android 官方文档 · avdmanager](https://developer.android.com/tools/avdmanager)
- [Android 官方文档 · 模拟器启动参数](https://developer.android.com/studio/run/emulator-commandline)
