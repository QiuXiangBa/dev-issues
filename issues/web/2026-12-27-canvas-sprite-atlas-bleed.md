---
title: "Canvas 放大精灵图时相邻帧渗入透明区域"
stack: "web"
platform: ["web"]
versions: ["Google Chrome 159.0.8154.113", "playwright-core 1.65.2"]
tags: [canvas, drawimage, sprite-sheet, texture-bleeding, hidpi, alpha]
project: "workplace"
status: solved
date: "2026-12-27"
---

## 现象

同一张精灵图在 1 倍画布上正常。使用 Canvas 2D 的 `drawImage` 放大到 2 倍后，部分动画帧顶部出现一条横线。原本透明的区域盖住了下层图像。取帧索引和矩形坐标均正确，控制台无异常。

下面的脚本在 Chrome 中可直接运行。上格为黑色，下格完全透明，只绘制下格，读取输出首行的 Alpha 值。

```js
function sample(scale, gap) {
  const sheet = document.createElement('canvas')
  sheet.width = 16
  sheet.height = 32
  const src = sheet.getContext('2d')
  src.fillRect(0, 0, 16, 16 - gap)
  const target = document.createElement('canvas')
  target.width = target.height = 16 * scale
  const ctx = target.getContext('2d')
  ctx.drawImage(sheet, 0, 16, 16, 16, 0, 0, target.width, target.height)
  return ctx.getImageData(8 * scale, 0, 1, 1).data[3]
}

console.log([sample(1, 0), sample(2, 0), sample(1, 2), sample(2, 2)])
```

当前环境实测为 `[0, 64, 0, 0]`。其他浏览器或缩放算法下数值可能不同。

## 原因

开启图像平滑时，缩放滤波可以采样源矩形外、仍在整张精灵图内的像素。上格的末行恰好有不透明像素，紧邻下格的透明首行。放大后，边缘采样混入上格颜色和透明度。源矩形使用整数坐标时也会发生。

## 解决方案

1. 制作图集时在相邻帧之间预留透明像素。示例给上格末尾留出两行透明黑，维持单元格尺寸和索引不变。横向也有紧贴的内容时，四边都要留出间隔，并按实际缩放比例验证。
2. 如果边界有有效内容，先扩展图集的单元格并更新取帧步长，或由固定底图覆盖接缝。不要直接擦除需要显示的边缘。无法修改图集时，可先按原始尺寸把单帧复制到独立画布，再从独立画布缩放。
3. 在 1 倍和 2 倍画布上逐帧验证。用 `getImageData` 检查应当透出的范围，断言 Alpha 全为 0。再检查下层图像与接缝处的像素，防止修复串帧后出现空白。读取坐标要换算到画布的实际像素，不能直接使用 CSS 坐标。

在 96 帧图集上加透明间隔并让底图覆盖接缝后，两种像素密度的透明区域检查均通过，固定区域与待机图像一致。

## 相关链接

[HTML Standard 中的 Canvas 图像绘制和缩放规则](https://html.spec.whatwg.org/multipage/canvas.html#drawing-images-to-the-canvas)
