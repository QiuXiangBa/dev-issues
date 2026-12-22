---
title: "Julius 强制对齐时长停顿后的音素时间戳提前"
stack: "common"
platform: []
versions: ["Julius 4.6", "segmentation-kit e0e8bba"]
tags: ["julius", "segmentation-kit", "forced-alignment", "silence", "audio"]
project: "Julius"
status: workaround
date: "2026-12-22"
---

## 现象

用 Julius 和 segmentation-kit 按已知音素序列对齐含两段短语的录音。中间有约一秒静音。程序正常结束，输出的音素种类、顺序和数量均正确，各区间也连续且在录音时长范围内。但第二段短语尚未起音，最后一个音素已经结束。用于逐字高亮或口型时，画面会在静音中抢先播放，等说话恢复后却不动了。

## 原因

检查干声波形和对齐标签，发现长停顿只分到很短的 `sp` 区间，后面的多个音素被挤到停顿前段，真正的第二段语音落到末尾静音标签的时间范围内。这种结果仍符合给定的标签顺序。保留零值采样的 `-nostrip` 已开启，单靠它无法保证停顿和实际起音匹配。这里只确认了该录音的错位方式，尚未确定模型选择这条路径的内部原因。

## 解决方案

1. 使用独立干声，保留原始采样时钟。对照波形或短时能量与音素边界，重点看最后一段有声区是否被吞入尾静音、连续多个音素是否挤在很短的时段内。弱音和清辅音可能低于能量阈值，应结合回听判断。
2. 如能确认两段之间有明显静音，从静音内选剪切点，为每段保留少量首尾余量。记录各段在原始 PCM 中的起始采样编号，再分别转成模型需要的单声道 16 kHz 音频。按实际读法拆分转写，分别运行强制对齐。
3. 去掉每段首尾的 `silB` 和 `silE`。以裁切前的采样率还原绝对时间，再把前段最后一个音素的终点至后段首个音素的起点标为 `sp`。不要将裁掉的静音从播放时间轴中删去。

```python
def on_source_clock(labels, first_sample, source_rate):
    offset = first_sample / source_rate
    return [(start + offset, end + offset, phone)
            for start, end, phone in labels if phone not in {"silB", "silE"}]

# left 和 right 已分别转换到原始录音的时间轴
gap_start, gap_end = left[-1][1], right[0][0]
if gap_end <= gap_start:
    raise ValueError("重新核对裁切位置和首尾静音")
merged = left + [(gap_start, gap_end, "sp")] + right
```

4. 复核音素序列、各段起止点和停顿两侧的实际发音。对逐拍字幕或口型，另取停顿中间的若干帧，确认没有激活下一段。用上述分句方式复测，第二段首音已落在干声重新起音处，停顿中不再出现提前高亮。

## 相关链接

- [Julius 4.6 源码](https://github.com/julius-speech/julius/tree/1604011abafa2751181767f785e9aa4740743c65)
- [segmentation-kit 对齐脚本](https://github.com/julius-speech/segmentation-kit/blob/e0e8bbaf98e27d19dfc6fe8312be607ad03592ad/segment_julius.pl)
