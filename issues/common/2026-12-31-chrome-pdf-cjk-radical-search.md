---
title: "Chrome 导出 PDF 的汉字被映射成部首，姓名显示正常却无法搜索"
stack: "common"
platform: ["web"]
versions: ["macOS", "Google Chrome 159.0.8154.113", "Playwright 1.62.1", "pypdf 6.21.4"]
tags: ["pdf", "chromium", "playwright", "cjk", "unicode", "tounicode", "pypdf", "pdf-search"]
project: "日语学习"
status: workaround
date: "2026-12-31"
---

## 现象

在 macOS 上用 Playwright 驱动 Chrome，通过 `page.pdf()` 打印含简体中文和日文的 HTML。所有文字都能正常显示，复制或搜索部分姓名时却匹配不到。例如抽取出的“⼩”为 U+2F29，常规汉字“小”为 U+5C0F。“⻄”和“西”也是两个不同码位。

可在初次检查时保留原始码位，再做归一化对比。以下示例只读 PDF。

```python
from collections import Counter
from pypdf import PdfReader
import unicodedata as ud

text = "".join(p.extract_text() or "" for p in PdfReader("input.pdf").pages)
raw = "".join(text.split())
print(Counter((c, f"U+{ord(c):04X}") for c in raw if 0x2E80 <= ord(c) <= 0x2FD5))
print("小西" in raw, "小西" in ud.normalize("NFKC", raw))
```

把示例检索词换成原稿中已知存在的词。局部采用字形相同的字体时，肉眼翻页不能排除问题。

## 原因

这批 PDF 的部分字体字形通过字体资源中的 `/ToUnicode` CMap 反查到康熙部首或中日韩部首补充区。字形绘制正常，文本层映射有误。对提取结果做 NFKC 可以处理多数康熙部首。例如“⼩”会转成“小”，但“⻄”“⻘”“⻨”等仍需结合原稿核对。仅在查验脚本里归一化也无法修好阅读器中的检索。

## 解决方案

1. 先确认原稿按普通汉字书写。针对不需要部首符号的普通正文，依据原稿对照确定可替换的字符。字典、偏旁教学和刻意区分字形的材料应按字体、字符码和上下文确认，避免整篇替换。
2. 使用 `PdfWriter("input.pdf", incremental=True)` 写入新文件。遍历各页字体资源，按间接对象去重，从每个 `/ToUnicode` 流的 `get_data()` 读取 CMap。本次字体都在页面的 `/Resources /Font` 下，其他导出器可能还需遍历 Form XObject。
3. 仅更正 Unicode 目标值。保留字形编码、字体程序、页面内容流和图片。下例只处理此次已核对的单字 BMP 目标，补充区映射按实际原稿增减。

```python
import unicodedata as ud
extra = str.maketrans("⻆⻋⻩⻔⻓⻄⻅⻬⻘⻚⻨⻢⻥⻉⻁⻝⻮⺟⻦⻜",
                     "角车黄门长西见齐青页麦马鱼贝虎食齿母鸟飞")

def corrected(cp):
    ch = chr(cp)
    if 0x2F00 <= cp <= 0x2FD5:
        return ord(ud.normalize("NFKC", ch))
    return ord(ch.translate(extra))
```

4. `beginbfchar` 中只改每条记录右侧目标，如 `<7D> <2F29>` 改为 `<7D> <5C0F>`。对 `beginbfrange` 的线性范围，先展开原始目标序列，逐一映射后写成显式目标数组。不能只修改起点，因为新目标未必连续。已有数组按数组项处理，遇到多码位合字、代理对或不熟悉的流格式单独检查。用 `stream.set_data()` 写回有变化的流，输出到新路径。
5. 从新文件重新提取文本，仅移除排版空白，不做 NFKC，逐项匹配原稿中的全部姓名。核对页数并比较修复前后逐页渲染所得的像素。可用 `pdftoppm -scale-to 700 -f 1 -l 1 -singlefile input.pdf` 从标准输出取得第一张 PPM，每次把两个页码改为同一目标页。用同一渲染器、相同比例比较两份 PPM 的字节。

本次三份文档共 45 页的渲染结果一致，姓名逐项匹配通过。常规整份重写时出现过少量像素差异，改为增量写入后消失。增量写入会保留旧版数据，不适合需要移除敏感原文的场景。

## 相关链接

- [Unicode 康熙部首码表](https://www.unicode.org/charts/PDF/U2F00.pdf)
- [Unicode 中日韩部首补充码表](https://www.unicode.org/charts/PDF/U2E80.pdf)
- [pypdf PdfWriter 接口](https://pypdf.readthedocs.io/en/stable/modules/PdfWriter.html)

