---
title: "Playwright 模拟时钟下首次测量元素位置偶尔发生亚像素偏移"
stack: "web"
platform: ["web"]
versions: ["Google Chrome 159.0.8154.113", "playwright-core 1.65.2"]
tags: [playwright, resize-observer, web-fonts, layout, clock, flaky-test]
project: "workplace"
status: solved
date: "2026-12-28"
---

## 现象

使用 Playwright 模拟时钟，切换到移动视口并重新加载页面。待页面里的按钮显示、字体就绪，再把模拟时钟推进 100 毫秒，记录一个静止元素的 `boundingBox()`。推进 7 秒后用 `assert.deepEqual` 比较，偶尔只有纵坐标不同。

一次复现实测，纵坐标从 374.11187744140625 变为 373.30181884765625，宽、高和横坐标相同。元素本身没有启用移动动画。重复运行相同用例可能通过。

## 原因

页面根据容器尺寸定位子元素。应用先测量一次，后续在容器的 `ResizeObserver` 回调里重新计算位置。移动布局和字体加载可能改变容器高度。直接等待字体就绪并推进模拟时钟，首次取样有机会落在应用更新位置之前。两次取样跨过布局更新时，就会把定位变化误判为动画。

## 解决方案

在应用已经安装观察器、目标可见且字体就绪后，临时观察应用实际使用的同一个容器。等到首次尺寸通知，再记录静止基准。示例中 `target` 是 Playwright Locator，位置由父容器尺寸决定。页面已经安装并暂停模拟时钟。

```js
await target.waitFor({ state: 'visible' })
await target.evaluate(async el => {
  await document.fonts.ready
  await new Promise(resolve => {
    const observer = new ResizeObserver(() => {
      observer.disconnect()
      resolve()
    })
    observer.observe(el.parentElement)
  })
})

await page.clock.runFor(100)
const start = await target.boundingBox()
await page.clock.runFor(7000)
assert.deepEqual(await target.boundingBox(), start)
```

保留精确坐标断言。对同一移动视口，在 1 倍和 2 倍像素密度下各连续重载 7 次，14 次都通过。另复跑了含字体、布局和动画切换的浏览器用例。

这个方法适用于容器已经可见、应用在收到尺寸通知后更新位置的情况。如果定位还依赖异步数据、延迟任务或其他资源，需继续等待应用自己的完成信号。单次尺寸通知无法保证后续不再发生布局变化。

## 相关链接

- [页面实际位置与 Canvas 图层采样差异的另一种排查方式](./2026-12-28-canvas-sprite-arm-overlay.md)
