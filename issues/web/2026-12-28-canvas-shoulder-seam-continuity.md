---
title: "Canvas 分层动画抬臂时肩线出现尖角，袖子接缝像贴片"
stack: "web"
platform: ["web"]
versions: ["Google Chrome 159.0.8154.113", "playwright-core 1.65.2"]
tags: [canvas, character-animation, shoulder, seam, bezier, compositing, regression-test]
project: "workplace"
status: solved
date: "2026-12-28"
---

## 现象

Canvas 角色抬臂时，袖子和躯干已经用同一张原画，颜色也接近，但肩头多了一个尖角，袖笼到腋下有一道很深的边。手臂向前伸时，衣袖看起来像贴在躯干上。放大静止、抬手、转肩和定姿几帧，分别停用袖子描边、投影、内部衣褶，能区分轮廓和明暗问题。

## 原因

躯干网格随旋转变形，袖子只跟随肩膀平移。两条曲线在接合处的位置和切线没有对齐，出现局部凹口。袖子的闭合轮廓又被整圈描边、投影，内部缝线仍画在固定的画布坐标。转肩时多条边缘叠在一起，阴影显得过深。

## 解决方案

1. 从变形后的衬衫肩线取连接点，复用躯干的变形函数。对连接点两侧的小段曲线取差，求切线方向。袖顶的第一段三次贝塞尔曲线沿这条切线伸向袖外侧。示例中肩线参数从手臂指向衣领，衣袖路径沿相反方向绘制。

```js
const rim = t => deformBlouse(...shoulderCurve(t))
const [x, y] = rim(t)
const [lx, ly] = rim(t - delta)
const [rx, ry] = rim(t + delta)
const scale = handleLength / Math.max(1e-6, Math.hypot(rx - lx, ry - ly))
path.moveTo(x, y)
path.bezierCurveTo(x - (rx - lx) * scale, y - (ry - ly) * scale,
                   controlX, controlY, nextX, nextY)
```

2. 袖子与躯干留少量重叠，防止抗锯齿混合时露出背景。只在朝向背景的外沿保留轮廓阴影，贴着躯干的一侧逐渐衰减。沿同一条袖笼边界画一道淡缝线，靠近腋下逐渐淡出。让局部折痕跨过两层的边界，位置跟着躯干上的腋下控制点，长度随屈臂变化。
3. 逐帧检查接合处。从衣身内部向上寻找明亮衣料与暗背景的交界，在相邻采样值之间做线性插值，按从袖外侧到衣领的顺序记录画布纵坐标。避开手指、头发高光和衣领。背景复杂时直接取衣服独立图层的 Alpha 边界。
4. 对预期向上平滑过渡的短肩线，画布纵坐标向下为正，记录轮廓回落的最大距离。下面的函数只用于该段轮廓。若肩部设计本身有褶边、垫肩或明显弧峰，应改为与原画轮廓做对照。

```js
function maxNotch(profile) {
  let highest = Infinity
  let drop = 0
  for (const y of profile) {
    highest = Math.min(highest, y)
    drop = Math.max(drop, y - highest)
  }
  return drop
}
```

一次 96 帧测试中，选取肩线上的 27 列像素，以 0.55 个画布像素为容差。调整前最大回落约 2.03 像素，87 帧超出容差。调整后的未压缩帧与视频解码帧均无超限。采样窗口和阈值需按素材重新确定。另对照原画、渲染帧和实际播放器，确认衣褶没有双线、亮度跳变或穿帮。

## 相关链接

- [Canvas 角色切换动作时衣服变色或身形跳变](./2026-12-28-canvas-sprite-arm-overlay.md)
