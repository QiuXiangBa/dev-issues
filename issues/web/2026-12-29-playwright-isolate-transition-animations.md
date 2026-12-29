---
title: "Playwright 检测页面过渡时被上次点击的动画干扰"
stack: "web"
platform: [web, h5]
versions: ["Google Chrome 159.0.8154.113", "Vue 3.5.47", "playwright-core 1.65.2"]
tags: [playwright, web-animations, getanimations, transition, flaky-test]
project: "workplace"
status: solved
date: "2026-12-29"
---

## 现象

在弹窗里切换列表，随即点击返回。页面和焦点都正确，Playwright 偶尔报 `AssertionError`，预期 `fade: true`，实测 `fade: false`。如果单独测返回，通常能通过。

## 原因

测试在点击后用 `dialog.getAnimations({ subtree: true })` 取得整个弹窗子树的动画，等待淡出结束，再采样淡入。上一次列表切换启动的局部动画也可能在这个集合里。

复现时列表淡入持续 150 ms，页面淡出和淡入分别持续 45 ms 和 105 ms。等到局部动画结束，页面淡入可能已经完成。此时再取动画集合就会漏掉它。可以在点击前后分别记录动画对象、目标元素、播放时间和时长，检查是否在等旧动画。

## 解决方案

在同一次浏览器端执行中，先记录点击前的动画对象，再点击并从后续采样中排除旧对象。保留对淡出和淡入两个阶段的独立断言。

```js
const phases = await button.evaluate(async control => {
  const dialog = control.closest('dialog')
  const read = () => dialog.getAnimations({ subtree: true })
  const previous = new Set(read())
  const fresh = () => read().filter(animation => !previous.has(animation))
  const hasFade = list => list.some(animation =>
    animation.effect?.getKeyframes().some(frame => 'opacity' in frame))
  const settle = list => Promise.allSettled(list.map(animation => animation.finished))

  control.click()
  const outgoing = fresh()
  await settle(outgoing)
  await new Promise(requestAnimationFrame)
  const incoming = fresh()
  await settle(incoming)
  return { out: hasFade(outgoing), in: hasFade(incoming) }
})
```

此方法适用于点击时创建新动画、淡出完成后创建淡入动画的组件。若应用复用同一动画对象进行反向播放，需另查目标、播放方向和时间变化。若淡出使用填充模式并持续留在集合中，还需从淡入采样中排除淡出对象。

## 验证

1. 在列表动画还未结束时触发页面返回，断言淡出和淡入都发生，目标页面、焦点和尺寸正确。
2. 在启用减少动态效果的环境下验证直接切换，避免把局部动画算成页面动画。
3. 不增加固定等待时间。用例在完整测试流程中通过，再独立连续通过两次。

## 相关链接

- [MDN · Element.getAnimations()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAnimations)
- [MDN · Animation.finished](https://developer.mozilla.org/en-US/docs/Web/API/Animation/finished)
