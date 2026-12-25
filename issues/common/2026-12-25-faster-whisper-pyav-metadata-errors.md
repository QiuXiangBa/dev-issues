---
title: "faster-whisper 传入 metadata_errors 导致 PyAV 打开音频失败"
stack: "common"
platform: []
versions: ["faster-whisper 1.2.1", "PyAV 19.0.2", "imageio-ffmpeg 0.8.1", "FFmpeg 9.0"]
tags: ["faster-whisper", "pyav", "metadata-errors", "asr", "ffmpeg", "audio-decoding"]
project: "new-chat-6"
status: workaround
date: "2026-12-25"
---

## 现象

将本地音频路径传给 `model.transcribe()` 时，程序在解码阶段中止。用同一文件单独调用 `faster_whisper.audio.decode_audio(str(local_file))` 也能复现。

```text
TypeError: open() got an unexpected keyword argument 'metadata_errors'
```

## 原因

在上述版本组合中，faster-whisper 的 `decode_audio()` 调用 `av.open(input_file, mode="r", metadata_errors="ignore")`。当前 PyAV 的 `open()` 不接受这个参数，识别模型尚未收到音频。可以先单独测试解码，避免误判为模型加载失败或音频损坏。

## 解决方案

用 FFmpeg 把本地文件解码成单声道、16 kHz、小端 float32 PCM，通过管道读入内存。把一维 NumPy 数组交给识别器即可跳过有冲突的文件解码步骤。以下示例假定 `model` 已加载，`local_file` 是本地文件路径。

```python
import shutil
import subprocess
import numpy as np

ffmpeg = shutil.which("ffmpeg")
if not ffmpeg:
    from imageio_ffmpeg import get_ffmpeg_exe
    ffmpeg = get_ffmpeg_exe()

raw = subprocess.check_output([
    ffmpeg, "-nostdin", "-v", "error", "-protocol_whitelist", "file",
    "-i", str(local_file), "-ac", "1", "-ar", "16000",
    "-f", "f32le", "pipe:1",
])
samples = np.frombuffer(raw, dtype="<f4")
if not samples.size or not np.isfinite(samples).all():
    raise ValueError("未解码出有效音频")
segments, info = model.transcribe(samples, language="ja")
print("".join(segment.text for segment in segments))
```

示例使用日语，其他语种可调整或省略 `language`。系统找不到 `ffmpeg` 命令时，示例会使用已安装的 `imageio-ffmpeg` 提供的可执行文件。只将解码得到的样本用于识别，保留交付原声。

验证时应迭代 `segments` 读取实际结果。实测 2.32 秒的 WAV 解码出 37,120 个采样，识别正常，源文件的 SHA-256 保持不变。短感叹词和长音有时会出现转写差异，需要回听确认。

## 相关链接

- [faster-whisper 1.2.1](https://pypi.org/project/faster-whisper/1.2.1/)
- [PyAV 19.0.2](https://pypi.org/project/av/19.0.2/)
- [imageio-ffmpeg](https://pypi.org/project/imageio-ffmpeg/)
