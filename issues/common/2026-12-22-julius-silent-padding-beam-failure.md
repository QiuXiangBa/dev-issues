---
title: "Julius 强制对齐在全零静音处提示 no nodes left in beam"
stack: "common"
platform: []
versions: ["Julius 4.6", "segmentation-kit e0e8bba"]
tags: ["julius", "segmentation-kit", "forced-alignment", "silence", "dither", "audio"]
project: "Julius"
status: workaround
date: "2026-12-22"
---

## 现象

为单声道 48 kHz、16 位 PCM 短句首尾各补 120 ms 的全零静音，转到 16 kHz 后交给 Julius 和 segmentation-kit 做音素强制对齐。部分片段没有生成完整的标签，日志中可见以下提示。

```text
ERROR: get_back_trellis_proceed: 00 _default: frame 3: no nodes left in beam, now terminates search
```

## 原因

对照试验中，音素序列、模型、补齐长度和采样率都保持不变。开启 `-nostrip` 后输入全零填充仍能复现，在临时分析副本加入微弱抖动后可以完成对齐。已确认这批片段对全零静音敏感，尚未定位 Julius 内部触发搜索中止的具体计算步骤。其他输入问题也可能产生同一日志。

## 解决方案

1. 先核对采样格式、音素表、片段范围和发音。查看报错帧是否落在全零区段。仅在确认该变量影响结果时使用下面的处理。
2. 将补齐和加抖动限制在临时分析副本内。浮点计算后再取整和限幅，原始音轨不参与写回。示例中的标准差为两个 16 位 PCM 量化单位，输入必须是整数 PCM。

```python
import numpy as np

def analysis_copy(pcm, rate=48000, seed=1):
    assert pcm.dtype == np.int16 and pcm.ndim == 1
    pad = round(0.12 * rate)
    data = np.pad(pcm.astype(np.float64), pad)
    data += np.random.default_rng(seed).normal(0, 2, data.size)
    return np.rint(data).clip(-32768, 32767).astype("<i2"), pad / rate
```

3. 将分析副本转成模型要求的单声道 16 kHz PCM。强制对齐后从输出时间中减去前置填充秒数，移除首尾静音标签。对照原干声检查音素顺序、句首句尾和句内长停顿。对齐时间必须落在原句范围内。
4. 保留原始音轨做播放和混音。用同一批片段关闭抖动再测，可复现开头搜索中止。恢复抖动后能返回完整音素序列。若仍失败，继续检查发音、模型及音频输入。

## 相关链接

- [Julius 4.6 源码](https://github.com/julius-speech/julius/tree/1604011abafa2751181767f785e9aa4740743c65)
- [segmentation-kit 对齐脚本](https://github.com/julius-speech/segmentation-kit/blob/e0e8bbaf98e27d19dfc6fe8312be607ad03592ad/segment_julius.pl)
- [对齐成功后长停顿处时间戳提前的处理](2026-12-22-julius-long-pause-misalignment.md)
