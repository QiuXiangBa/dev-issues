---
title: "@napi-rs/canvas 加载含 SVG 元数据的 PNG 时误报 Invalid SVG image"
stack: "web"
platform: ["backend"]
versions: ["Node.js 24.20.0", "@napi-rs/canvas 0.1.100", "sharp 0.35.5", "macOS 27.2.1 arm64"]
tags: ["nodejs", "napi-rs-canvas", "loadimage", "png", "svg", "cabx", "metadata", "sharp", "imagedata", "video-export"]
project: "日语学习"
status: solved
date: "2026-12-30"
---

## 现象

浏览器能显示 PNG，Node.js 批量导出视频时，`await loadImage(bytes)` 却抛出 `Error: Invalid SVG image`，堆栈指向 `@napi-rs/canvas/load-image.js` 的 `createImage`。同批 WebP 能正常加载。排查起点是读取素材的步骤，此时还没有向 FFmpeg 送帧。

## 原因

两个失败样本的前 8 字节均为 PNG 签名 `89 50 4E 47 0D 0A 1A 0A`。两者的 `caBX` 辅助块都从字节偏移 33 开始，偏移 305 处都有 `<svg`。在上述版本中，元数据里的这个标记会触发格式误判，加载器把整个 PNG 当作 SVG 解析。

用同一份 PNG 做对照，在 `IHDR` 后插入合法的 `tEXt` 块，分别写入下面的内容并重算该块 CRC。两组像素数据相同。

| 辅助块内容（`\0` 代表一个零字节） | `loadImage` 实测 |
|---|---|
| `demo\0<svg>` | 抛出 `Invalid SVG image` |
| `demo\0<abc>` | 正常加载 |

`caBX` 本身不能作为失败判据。排查时先核对完整 PNG 签名，检查 `bytes.indexOf('<svg')`，再用另一解码器读取实际像素。仅凭扩展名、MIME 类型或报错信息都无法判定文件已损坏。

### 最小复现

用 Node.js 24 运行下面的独立脚本。它在内存里给同一张 2 × 2 透明 PNG 加两种文本，不需要生产素材。

```js
const sharp = require('sharp')
const { loadImage } = require('@napi-rs/canvas')
const { crc32 } = require('node:zlib')

async function reproduce() {
  const png = await sharp({ create: {
    width: 2, height: 2, channels: 4, background: '#0000'
  }}).png().toBuffer()
  for (const text of ['<abc>', '<svg>']) {
    const chunk = Buffer.from('tEXtdemo\0' + text)
    const size = Buffer.alloc(4)
    const crc = Buffer.alloc(4)
    size.writeUInt32BE(chunk.length - 4)
    crc.writeUInt32BE(crc32(chunk))
    const bytes = Buffer.concat([png.subarray(0, 33), size, chunk, crc, png.subarray(33)])
    try {
      console.log(text, (await loadImage(bytes)).width)
    } catch (error) {
      console.log(text, error.message)
    }
  }
}
reproduce().catch(console.error)
```

## 解决方案

在加载入口给静态 PNG 单独分流。用 `sharp` 解码成 8 位 sRGB RGBA，再通过 `ImageData` 和 `putImageData` 写入离屏画布。这样可以保留源文件及其元数据，后续照常调用 `ctx.drawImage(source, ...)`。其他格式沿用原加载器。

```js
const sharp = require('sharp')
const { createCanvas, ImageData, loadImage } = require('@napi-rs/canvas')
const pngSignature = Buffer.from('89504e470d0a1a0a', 'hex')

async function loadForCanvas(bytes) {
  if (!Buffer.isBuffer(bytes)) throw new TypeError('需要原始文件 Buffer')
  if (!bytes.subarray(0, 8).equals(pngSignature)) return loadImage(bytes)

  const { data, info } = await sharp(bytes)
    .toColourspace('srgb')
    .ensureAlpha()
    .raw({ depth: 'uchar' })
    .toBuffer({ resolveWithObject: true })

  const { width, height, channels } = info
  if (channels !== 4 || data.length !== width * height * 4) {
    throw new Error('预期为每像素 4 字节的 RGBA 数据')
  }
  const rgba = new Uint8ClampedArray(data.buffer, data.byteOffset, data.byteLength)
  const canvas = createCanvas(width, height)
  canvas.getContext('2d').putImageData(new ImageData(rgba, width, height), 0, 0)
  return canvas
}

module.exports = { loadForCanvas }
```

传入从文件读取的 `Buffer`。若来源是 Base64 数据 URL，先去掉逗号前的头部，执行 `Buffer.from(payload, 'base64')`。分镜逐帧重用同一素材时，缓存解码后的画布。绘制带透明度的图片时保留 Alpha，避免先铺底色。

### 验证

- 两张出错原图均为 1672 × 941。改用上述路径后，画布尺寸正确，`getImageData` 读回的 RGBA 与这两张图的解码结果逐字节一致。
- 原始 PNG 文件保持不变。同批 WebP 继续走原加载器，整段视频成功导出并完成解码检查。
- 对半透明图另查边缘与 Alpha。画布内部的预乘与反预乘可能给 RGB 引入舍入误差，不能把上述两个样本的字节一致性推广到所有透明图。

## 相关链接

- [@napi-rs/canvas 0.1.100](https://www.npmjs.com/package/@napi-rs/canvas/v/0.1.100)
- [sharp 0.35.5](https://www.npmjs.com/package/sharp/v/0.35.5)
