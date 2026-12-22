---
title: "FFmpeg 9 导出 H.264 时 BT.709 三原色和传递特性仍显示 unknown"
stack: "common"
platform: []
versions: ["FFmpeg 9.0", "PyAV 19.0.2"]
tags: ["ffmpeg", "h264", "bt709", "mp4", "color-metadata", "libx264"]
project: "日语学习"
status: workaround
date: "2026-12-22"
---

## 现象

macOS Apple Silicon 上，从 RGBA 原始帧编码 1920×1080、60 fps 的 H.264 MP4。滤镜指定 `scale=in_range=full:out_range=tv:out_color_matrix=bt709,format=yuv420p`，输出也给了 `-colorspace bt709 -color_primaries bt709 -color_trc bt709`。但 FFmpeg 读取文件仍报告 `yuv420p(tv, bt709/unknown/unknown, progressive)`。

## 原因

检查本例的 H.264 SPS 中的 VUI，发现矩阵系数为 1，三原色与传递特性都为 2（未指定）。实际写进码流的三项标签没有完整保留。指定像素转换矩阵并不能保证另两项标签都已写入。本次只定位到码流字段，未确定是哪个编码或封装环节丢失了标签。

## 解决方案

先核实源素材及转换流程确实以有限范围 BT.709 为输出目标。下面的操作只修改标记，不能修正像素范围、错误的色彩变换或 HDR 内容。

先检查码流。以下命令需要 FFmpeg 带有 `trace_headers` 位流滤镜。

```sh
ffmpeg -hide_banner -i input.mp4 -map 0:v:0 -c:v copy -frames:v 1 \
  -bsf:v trace_headers -f null - 2>&1 | \
  grep -E 'video_full_range_flag|colour_primaries|transfer_characteristics|matrix_coefficients'
```

对只有一条 H.264 视频轨和可选音频的 MP4，另存新文件。给码流补齐 VUI 字段，同时向 MP4 写入色彩信息。

```sh
ffmpeg -n -i input.mp4 -map 0:v:0 -map '0:a?' -c copy \
  -bsf:v h264_metadata=colour_primaries=1:transfer_characteristics=1:matrix_coefficients=1 \
  -color_primaries 1 -color_trc 1 -colorspace 1 \
  -movflags +faststart+write_colr fixed.mp4
```

将检查命令的输入改为 `fixed.mp4`。本例中 `video_full_range_flag` 始终为 0，三原色、传递特性、矩阵系数由 2、2、1 变为 1、1、1，FFmpeg 读回 `yuv420p(tv, bt709, progressive)`。分段渲染时，先确认各段的目标色彩规格一致，再在最终封装时统一处理。还应复核轨道、时长和章节。

## 相关链接

- [FFmpeg 的 h264_metadata 位流滤镜](https://ffmpeg.org/ffmpeg-bitstream-filters.html#h264_005fmetadata)
- [FFmpeg 的 trace_headers 位流滤镜](https://ffmpeg.org/ffmpeg-bitstream-filters.html#trace_005fheaders)
