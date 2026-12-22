---
title: "Apple Silicon 编译 Julius 4.6 时 bit_AVX 和 bit_FMA 未声明"
stack: "common"
platform: []
versions: ["Julius 4.6", "Apple Clang 21.0.0"]
tags: ["julius", "macos", "apple-silicon", "arm64", "neon", "simd", "cpuid"]
project: "Julius"
status: workaround
date: "2026-12-22"
---

## 现象

在 Apple Silicon 的 macOS 上原生编译 Julius 4.6（提交 `1604011abafa2751181767f785e9aa4740743c65`），配置阶段检测到 NEON，但执行 `make -j3 julius` 时在 `libsent/src/phmm/calc_dnn.c` 停止。

```text
src/phmm/calc_dnn.c:80:13: error: use of undeclared identifier 'bit_AVX'
src/phmm/calc_dnn.c:83:13: error: use of undeclared identifier 'bit_FMA'
```

## 原因

该版本里，决定是否引入 `cpuid.h` 的条件包含 `__aarch64__`，而 `cpu_id_check()` 选择 ARM 分支时只检查 `__arm__` 和 `TARGET_OS_IPHONE`。在此次原生 arm64 构建中，前者跳过了 x86 头文件，后者却进入 x86 指令检测分支，导致 CPUID 相关标识符未声明。

`libsent/include/sent/config.h` 中的 `HAS_SIMD_NEON` 和 `HAS_SIMD_NEONV2` 会启用这段 SIMD 检测逻辑。对于只使用 HMM 声学模型的日语音素强制对齐，可关闭 DNN 的 NEON 加速，绕开该分支。

## 解决方案

进入上述版本的 Julius 源码根目录。若上次已生成 Makefile 并编译过，先执行 `make clean`。重新配置时增加 `--disable-neon`。下面保留了实测构建所用的其他选项，前后两次构建仅变更 NEON 开关。示例前缀可以换成本机目录。

```sh
CFLAGS="-O2 -std=gnu11 -Wno-error=implicit-function-declaration -Wno-error=int-conversion -Wno-error=incompatible-function-pointer-types -fcommon" \
  ./configure --prefix="$HOME/.local" --disable-openmp --without-sndfile \
    --disable-plugin --disable-neon
make -j3 julius
grep 'HAS_SIMD_NEON' libsent/include/sent/config.h
file julius/julius
./julius/julius -version
```

修复后，两个 NEON 宏在配置头文件中都显示为 `#undef`，二进制格式为 `Mach-O 64-bit executable arm64`，版本输出为 `JuliusLib rev.4.6 (fast)`。使用 segmentation-kit 的单音素 HMM 模型完成了实际日语录音的强制对齐，并核对了输出的音素顺序和时间范围。

此方案会停用该构建的 DNN NEON 加速。有 DNN 吞吐需求时，应先核对目标版本是否已统一 ARM 检测条件，再做性能测试。

## 相关链接

- [Julius 的头文件选择和 CPU 检测分支](https://github.com/julius-speech/julius/blob/1604011abafa2751181767f785e9aa4740743c65/libsent/src/phmm/calc_dnn.c#L12-L89)
- [libsent 的 NEON 配置选项](https://github.com/julius-speech/julius/blob/1604011abafa2751181767f785e9aa4740743c65/libsent/configure.in#L80-L84)
- [Julius 日语音素对齐工具包](https://github.com/julius-speech/segmentation-kit)
