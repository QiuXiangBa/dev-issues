---
title: "Figma 云端 MCP 报 read-only mode 时，用已获编辑权限的桌面插件写入并回读验证"
stack: "ai-tools"
platform: [web]
versions: ["macOS 27.2.1", "Figma Desktop 126.13.7", "Codex Figma plugin 28.0.0", "Figma Plugin API 1.0.0"]
tags: [figma, mcp, use-figma, read-only, desktop-plugin, macos]
project: "1-6"
status: workaround
date: "2026-12-23"
---

## 现象

Figma 云端 MCP 能读取目标文件的图层和截图，`use_figma` 也能执行查询。但创建变量集合和画板时，分别收到以下报错。

```text
Error: in createVariableCollection: Can't call "createVariableCollection" in read-only mode
Error: in createAutoLayout: Can't call "createAutoLayout" in read-only mode
```

同一个文件在已登录的 Figma 桌面端可编辑。云端 `whoami` 返回 Full 席位，`figma.mode` 返回 `default`，两个结果都不能证明当前云端调用有写权限。

## 原因

可以确认的是，当前云端调用运行在只读模式，创建操作被拒绝。没有证据说明只读模式由哪项账号、文件或连接器设置触发。新建会话后仍出现相同错误。

先区分两种情况。若桌面端也只能查看，应先取得文件编辑权限。若桌面端可以编辑，且用户已授权修改该文件，可用桌面端开发插件完成限定范围的写入，再通过云端读取结果。本次桌面 Dev Mode MCP 仅提供读取工具，真正的写入由本地开发插件执行。

## 解决方案

1. **记录基线。** 用 `get_metadata` 保存目标页及原有顶层节点的 ID、名称、位置和尺寸。失败后先复查有无部分写入，防止重复生成。
2. **核对目标。** 在桌面端打开同一文件和页面，确认有编辑权限。插件写入前检查页面 ID 和关键源节点的所属页面。给新增区域设定唯一名称，重跑时检测到已有结果就停止，避免覆盖原稿。
3. **准备本地插件。** 在本次使用的 `manifest.json` 中设置 `"editorType": ["figma"]`、`"documentAccess": "dynamic-page"` 和 `"networkAccess": {"allowedDomains": ["none"]}`。用 `figma.getNodeByIdAsync` 读取已有素材，用 `clone()` 或 `createInstance()` 复用。将新增区域放在原稿右侧，记录本次新建的节点、样式和变量集合。失败时只回滚本次创建的对象。
4. **使用桌面端支持的布局接口。** 在本次本地插件中先调用 `figma.createFrame()`，再设置 `layoutMode`。修改字体前，用 `figma.listAvailableFontsAsync()` 确认字体名称，再执行 `figma.loadFontAsync()`。
5. **导入并运行。** 在 Figma 桌面端选择 Plugins → Development → Import plugin from manifest…，选中本地清单，再从 Development 菜单运行该插件。窗口若停在旧画面，先将文稿切到前台，查看插件反馈并回读云端，确认状态后再决定是否重试。
6. **验证写入。** 云端重新读取同一页面，核对原有节点的名称、位置、尺寸及层级，确认新增区域只有一份。检查组件变体数、实例关联、可编辑文本和变量绑定，再用 `get_screenshot` 查看排版、文字裁切及状态差异。验证通过后，可从开发插件列表移除本次临时插件。

### 本次同时遇到的变量名错误

桌面端若报 `in createVariable: invalid variable name`，检查传给 `createVariable` 的名称。本次将变量路径 `价格/Lv.1/月卡` 改为 `价格/Lv1/月卡` 后创建成功。界面显示文本仍可保留 `Lv.1`。这与云端的只读错误是两个独立问题。

### 验证结果

云端回读确认新增页面和组件已同步，原有图层的结构与位置保持不变。桌面端写入可用，云端只读模式的触发原因仍待确认。

## 相关链接

- [云端 MCP 未授权时通过桌面端 Dev Mode MCP 读取设计稿](./2026-09-16-figma-mcp-unauthorized-use-desktop-dev-mode.md)
