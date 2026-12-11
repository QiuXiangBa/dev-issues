---
title: "腾讯智聆把 p.e 拆成两个词，单词评测返回 4104"
stack: common
platform: [ios, android]
versions: ["QCloudSOE iOS 2.0.10", "qcloud-soe-android 2.0.10"]
tags: [tencent-cloud, soe, speech-evaluation, ref-text, initialism, error-4104]
project: kakaai
status: solved
date: 2026-12-11
---

## 现象

英语单词练习中，按字母读出 `p.e` 后，腾讯智聆返回服务端错误码 `4104`，客户端显示 `S4104`。使用同一段 “P E” 录音和同一份参考文本做对照，只切换评测模式。

| 参考文本（ref_text） | 评测模式（eval_mode） | 服务端实测结果 |
| --- | --- | --- |
| `p.e` | `0` 单词 | 返回 `4104`，提示参考文本超过当前模式的字数限制 |
| `p.e` | `1` 句子 | 返回 `0` 和建议分，逐词结果为 `p`、`e` |

## 原因

客户端按空白字符拆词，把没有空格的 `p.e` 计为一个词。腾讯的英文单词模式只允许一个词，而句子模式的逐词结果证实，引擎把这份文本拆成了两个字母。因此，同一个输入在客户端与服务端得到的词数不同。

## 解决方案

在单词练习选择评测模式时，先去掉首尾空白，再用 `[A-Za-z](?:\.[A-Za-z])+\.?` 匹配整个词条。该规则要求至少两个单独的英文字母，中间用句点分隔，最后可带一个句点。命中时选择句子模式，把词条原文传给 `ref_text`。已有的多词词组继续走句子模式。

| 选模式的回归用例 | 预期模式 |
| --- | --- |
| `p.e`、` P.E. `、`U.S.A.`、`look up` | 句子 |
| `piece`、`PE`、`Dr.`、`A.`、`don't` | 单词 |

iOS 和 Android 真机均已用 `p.e` 验收。回归时读出两个字母并确认页面显示评分。接口层同时核对成功码、建议分和两个逐词结果，分数随录音变化。

## 相关链接

- [腾讯云智聆服务端错误码](https://cloud.tencent.com/document/product/1774/107497)
- [腾讯云智聆英文评测模式与文本长度限制](https://cloud.tencent.com/document/product/1774/107373)
