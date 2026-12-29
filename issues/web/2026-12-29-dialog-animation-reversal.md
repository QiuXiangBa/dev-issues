---
title: "Web Animations 弹窗展开途中返回时先跳到最大高度"
stack: "web"
platform: ["web", "h5"]
versions: ["Google Chrome 159.0.8154.113", "Vue 3.5.47", "playwright-core 1.65.2"]
tags: [web-animations, dialog, interruption, vue, playwright]
project: "workplace"
status: solved
date: "2026-12-29"
---

## 现象

在同一弹窗内切换长短两个页面，外框随内容展开或收回，右上角按钮跟随移动。等展开结束后返回一切正常。在展开过程中立即返回，外框会先跳到最大高度，再开始收回，右上角按钮也会跳动。只检查两个终点无法发现这个问题。

## 原因

点击捕获阶段调用了 `Animation.cancel()`。此时新页面已挂载，取消动画会移除对高度、位移和透明度的临时影响。随后用 `getBoundingClientRect()` 测到的是新页面的最终布局，丢失了用户刚刚看到的中间帧。

## 解决方案

区分两种状态。旧页面尚未切换时，新的操作可以直接取消待执行的切换。新页面已挂载且仍在展开时，先保留当前帧，再开始反向切换。

1. 仅暂停本次切换创建的动画。记录播放时间后暂停并写回时间。在这个状态下，读取当前透明度并从该值淡出。让高度和按钮位移保持到换页。

```js
for (const effect of running) {
  const time = effect.currentTime ?? 0
  effect.pause()
  effect.currentTime = time
}
const opacity = getComputedStyle(content).opacity
const fade = content.animate({ opacity: [opacity, '0'] }, {
  duration: 55, easing: 'ease-in', fill: 'forwards',
})
```

2. 等淡出完成，读取弹窗高度和按钮相对弹窗的坐标。换页、等待 Vue 的 `nextTick()`，再移除上轮动画，读取新布局。上述操作应在浏览器下一次绘制前完成。以刚才的可见高度为起点，向目标高度过渡。若短页面受 `max-height` 限制，同时动画化 `height` 和 `max-height`，避免被上限提前截断。
3. 按钮位移用先前和当前的相对坐标之差。容器使用 CSS `zoom` 时，把视口坐标差除以缩放倍数，再用 `translate` 过渡到零位移。
4. 每轮切换持有独立的动画列表。用 `Promise.allSettled` 等待 `finished`，每个异步边界都核对当前轮次，防止旧回调覆盖新的切换。关闭、卸载时释放暂停和运行中的动画。系统开启减少动态效果时直接切页。

## 回归验证

用浏览器测试把该组动画的 `currentTime` 设到各自时长的 25%，在同一轮脚本中触发返回。分别记录点击前、点击后以及反向动画起始帧的矩形。检查三个时刻的弹窗高度、按钮相对横坐标和纵坐标，差值均应小于 1 CSS 像素。再验证返回终点与初始位置一致。连续往返 10 次后，检查弹窗没有残留动画、内联高度或焦点丢失。

不要只等待固定毫秒数。浏览器刷新率和测试机负载会改变实际采到的帧。

## 相关链接

- [Animation.cancel()](https://developer.mozilla.org/en-US/docs/Web/API/Animation/cancel)
- [Animation.currentTime](https://developer.mozilla.org/en-US/docs/Web/API/Animation/currentTime)
- [Element.getBoundingClientRect()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect)
