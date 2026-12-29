---
title: "小屏原生 dialog 打开时自动滚到末尾，标题和开头不可见"
stack: "web"
platform: [web, h5]
versions: ["Chrome 159", "Vue 3.5.47", "Playwright 1.65.2"]
tags: [dialog, showmodal, focus, scroll, accessibility, playwright]
project: "workplace"
status: solved
date: "2026-12-28"
---

## 现象

长文说明弹窗在桌面显示正常，缩小窗口后，刚打开就看到末段和底部确认按钮，标题和首段已经滚出视野。Chrome 在 320×568 竖屏和 667×375 横屏下，分别测得初始 `scrollTop` 为 168 和 157 像素。没有执行手动滚动，控制台也没有报错。

## 原因

用 `showModal()` 打开原生 `<dialog>` 时，浏览器会设置初始焦点。复现时正文前没有可聚焦元素，底部确认按钮是第一个可聚焦控件。浏览器将按钮滚入视野，窄屏换行或横屏高度不足时，开头便被滚走。检查 `document.activeElement`、弹窗的 `scrollTop` 和标题的位置可以区分焦点滚动与内容被裁切。[MDN 说明了原生弹窗的焦点行为](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)。

## 解决方案

将带可访问名称的关闭按钮放在标题旁，作为弹窗第一个可聚焦控件。保留底部确认按钮，用户读完后可以直接关闭。使用原生关闭行为，验证按 Esc 只关最上层弹窗，焦点回到触发按钮。

```html
<dialog id="help" aria-labelledby="help-title">
  <h2 id="help-title">使用说明</h2>
  <form method="dialog">
    <button aria-label="关闭说明">×</button>
    <p>第一段说明……</p>
    <!-- 其余正文 -->
    <button>我知道了</button>
  </form>
</dialog>
```

如果设计中没有顶部按钮，可以按 [WAI-ARIA 对长内容弹窗的建议](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) 给标题设置 `tabindex="-1"`，打开时将焦点放在标题上。单独重置滚动位置仍可能让键盘焦点停留在屏幕外。

### 回归验证

使用足够长的正文保证小屏会溢出。打开后先读取位置，避免点击或聚焦弹窗内的其他控件改变滚动状态。验证首次打开、滚到底后重新打开和横竖屏切换。

```js
for (const viewport of [{ width: 320, height: 568 }, { width: 667, height: 375 }]) {
  await page.setViewportSize(viewport)
  const trigger = page.getByRole('button', { name: '打开说明' })
  const help = page.getByRole('dialog', { name: '使用说明' })
  await trigger.click()
  assert.ok(await help.evaluate(el => el.scrollHeight > el.clientHeight))
  assert.equal(await help.evaluate(el => el.scrollTop), 0)
  await help.getByRole('button', { name: '我知道了' }).click()
  await trigger.click()
  assert.equal(await help.evaluate(el => el.scrollTop), 0)
  await page.keyboard.press('Escape')
  assert.ok(await trigger.evaluate(el => el === document.activeElement))
}
```
