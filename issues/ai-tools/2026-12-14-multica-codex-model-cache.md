---
title: "升级 Codex CLI 后，Multica 刷新模型仍显示旧列表"
stack: "ai-tools"
platform: []
versions: ["Multica Desktop 0.14.1", "Codex CLI 0.172.0 → 0.177.4"]
tags: [macos, multica, codex, cli, model-cache, daemon]
project: "code"
status: solved
date: "2026-12-14"
---

## 现象

升级后，终端的 Codex CLI 能列出 GPT-6.3-Astra。Multica 本机运行时也已显示新版 CLI，但智能体的模型菜单仍只有 8 项，连续点“刷新模型”也看不到新模型。

## 原因

Multica 0.14.1 的后台进程会按提供方和运行命令缓存模型列表。前 15 分钟直接返回缓存。第 15 到 30 分钟内首次请求仍返回旧列表，同时异步更新缓存。超过 30 分钟后，请求会等待重新获取结果。

本次升级前已缓存旧列表。退出再打开桌面端后，后台进程仍在运行，缓存也保留了。

## 解决方案

1. 用 `codex --version` 和 `codex debug models` 确认终端版本和目标模型。若 CLI 本身也缺少目标模型，先排查 CLI 版本和账号可用性。
2. 在 Multica 的“设置 → 运行时”中查看智能体实际使用的机器和 Codex 版本，确认已经识别新版 CLI。
3. 从后台上次成功获取列表起算，满 15 分钟后，在“团队 → 智能体 → 模型”点“刷新模型”。等几秒，再点一次以读取后台更新的结果。若不清楚缓存时间，可从确认新版 CLI 生效时起等 15 分钟再试。
4. 本次实测第二次刷新后，菜单从 8 项变成 9 项，GPT-6.3-Astra 出现在首位。已选模型仍为 GPT-6.2-Astra，刷新不会自动切换智能体配置。

## 相关链接

- [Multica v0.14.1 模型缓存时长](https://github.com/multica-ai/multica/blob/v0.14.1/server/pkg/agent/models.go#L174-L198)
- [缓存命中和后台更新逻辑](https://github.com/multica-ai/multica/blob/v0.14.1/server/pkg/agent/models.go#L590-L626)
