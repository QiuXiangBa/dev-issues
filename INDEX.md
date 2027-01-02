# 索引

由 `scripts/index.sh` 自动生成，不要手改。共 113 条。

## ai-tools

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| workaround | 2026-12-25 | [Irodori-TTS 短句夹带额外音节，自动转写仍与原文一致](issues/ai-tools/2026-12-25-irodori-extra-syllables-asr.md) | backend | irodori-tts, japanese, speech-synthesis, asr, audio-qa |
| workaround | 2026-12-23 | [Figma 云端 MCP 报 read-only mode 时，用已获编辑权限的桌面插件写入并回读验证](issues/ai-tools/2026-12-23-figma-mcp-readonly-desktop-plugin.md) | web | figma, mcp, use-figma, read-only, desktop-plugin, macos |
| solved | 2026-12-14 | [升级 Codex CLI 后，Multica 刷新模型仍显示旧列表](issues/ai-tools/2026-12-14-multica-codex-model-cache.md) |  | macos, multica, codex, cli, model-cache, daemon |
| workaround | 2026-11-16 | [Magpie 自动填写密钥后获取模型报 401：真实粘贴同步输入状态](issues/ai-tools/2026-11-16-magpie-key-input-state-401.md) |  | magpie, codex, cua, macos, wails, webview, input-events, api-key, http-401 |
| solved | 2026-11-12 | [Magpie 接入 Claude Code 扩展时旧模型环境变量覆盖配置](issues/ai-tools/2026-11-12-magpie-vscode-claude-env-override.md) |  | magpie, vscode, claude-code, environment-variables, model-routing, streaming |
| solved | 2026-11-12 | [Codex 操作飞书多维表格批量粘贴错位：确认网格选区、保留双格式剪贴板并回读校验](issues/ai-tools/2026-11-12-feishu-grid-paste-focus-recovery.md) | web | codex, cua, feishu, bitable, clipboard, html, grid-selection, data-validation |
| solved | 2026-09-29 | [Figma 导出 SVG 的硬投影滤镜（hardAlpha + feOffset）光栅化后边缘锯齿：改画实体偏移副本](issues/ai-tools/2026-09-29-figma-svg-drop-shadow-filter-aliased-edges.md) | ios, web | figma, svg, drop-shadow, filter, svg-rasterize, wkwebview, antialiasing, design-to-code |
| solved | 2026-09-16 | [Figma 旋转存储的画板：多层 SVG 素材用 JSX 转 HTML 整页反旋转后 WKWebView 光栅化](issues/ai-tools/2026-09-16-figma-rotated-artboard-svg-assets-via-html.md) | ios, web | figma, mcp, design-to-code, svg-rasterize, wkwebview, tailwind, rotated-artboard, claude-code |
| solved | 2026-09-16 | [Figma 云端 MCP 未授权时改走桌面端 Dev Mode 本地 MCP 读设计稿](issues/ai-tools/2026-09-16-figma-mcp-unauthorized-use-desktop-dev-mode.md) | ios, web | figma, mcp, oauth, design-to-code, claude-code, json-rpc, svg-rasterize |
| solved | 2026-09-08 | [流式调用下 tool&#95;use 的 input 解析失败](issues/ai-tools/2026-09-08-tool-use-json-truncated.md) | backend | claude-api, tool-use, streaming, json-parse, max-tokens |

## common

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| workaround | 2027-01-02 | [macOS 在 4T NTFS 外接盘上独占改名失败（RENAME&#95;EXCL，Errno 45）](issues/common/2027-01-02-macos-ntfs-exclusive-rename.md) |  | macos, ntfs, ntfstool, renamex-np, rename-excl, enotsup, file-transfer |
| workaround | 2026-12-31 | [Chrome 导出 PDF 的汉字被映射成部首，姓名显示正常却无法搜索](issues/common/2026-12-31-chrome-pdf-cjk-radical-search.md) | web | pdf, chromium, playwright, cjk, unicode, tounicode, pypdf, pdf-search |
| solved | 2026-12-27 | [FFmpeg 合成同屏视频时进度条在章节切换首帧变暗](issues/common/2026-12-27-ffmpeg-progress-bar-edge-dimming.md) |  | ffmpeg, libx264, h264, progress-bar, edge-dimming, video-overlay, pyav |
| workaround | 2026-12-25 | [faster-whisper 传入 metadata&#95;errors 导致 PyAV 打开音频失败](issues/common/2026-12-25-faster-whisper-pyav-metadata-errors.md) |  | faster-whisper, pyav, metadata-errors, asr, ffmpeg, audio-decoding |
| workaround | 2026-12-23 | [macOS 上 Mihomo 测试 TUIC v5 超时，切换出站网卡后出现 x509 名称不匹配](issues/common/2026-12-23-mihomo-tuic-tun-tls.md) |  | macos, mihomo, tuic, tun, quic, tls, x509, certificate-pinning |
| workaround | 2026-12-23 | [macOS 自启动时 LaunchAgent 写入外接盘报 Operation not permitted](issues/common/2026-12-23-macos-launchagent-external-drive-permission.md) |  | macos, launchagent, launchd, external-drive, permissions, ntfs, ntfstool, python, sqlite, wal |
| workaround | 2026-12-22 | [Julius 强制对齐在全零静音处提示 no nodes left in beam](issues/common/2026-12-22-julius-silent-padding-beam-failure.md) |  | julius, segmentation-kit, forced-alignment, silence, dither, audio |
| workaround | 2026-12-22 | [Julius 强制对齐时长停顿后的音素时间戳提前](issues/common/2026-12-22-julius-long-pause-misalignment.md) |  | julius, segmentation-kit, forced-alignment, silence, audio |
| workaround | 2026-12-22 | [Apple Silicon 编译 Julius 4.6 时 bit&#95;AVX 和 bit&#95;FMA 未声明](issues/common/2026-12-22-julius-apple-silicon-disable-neon.md) |  | julius, macos, apple-silicon, arm64, neon, simd, cpuid |
| workaround | 2026-12-22 | [FFmpeg 9 导出 H.264 时 BT.709 三原色和传递特性仍显示 unknown](issues/common/2026-12-22-ffmpeg-h264-bt709-color-tags.md) |  | ffmpeg, h264, bt709, mp4, color-metadata, libx264 |
| workaround | 2026-12-19 | [macOS 上 Mountee 将 NTFS 卷显示为 Untitled 且可用空间为 0 B](issues/common/2026-12-19-macos-mountee-ntfs-zero-free-space.md) |  | macos, ntfs, fskit, mountee, ntfstool, sqlite, wal |
| solved | 2026-12-11 | [腾讯智聆把 p.e 拆成两个词，单词评测返回 4104](issues/common/2026-12-11-tencent-soe-dotted-initialism.md) | ios, android | tencent-cloud, soe, speech-evaluation, ref-text, initialism, error-4104 |
| workaround | 2026-12-03 | [Android 37.1 模拟器持续 offline，avdmanager 生成的 target 为 android-0](issues/common/2026-12-03-avdmanager-android-zero-target.md) | android | android-emulator, avdmanager, adb, apple-silicon, hvf |
| workaround | 2026-11-24 | [ArkUI 组件自定义 getter 在转译后缺失，系统返回键跳过弹层](issues/common/2026-11-24-arkui-component-getter-omitted.md) |  | harmonyos, arkui, arkts, getter, transpilation, back-navigation |
| workaround | 2026-11-20 | [HarmonyOS 部分 SVG 图形在模拟器中缺失：离线转透明 PNG 规避](issues/common/2026-11-20-harmony-svg-partial-rendering.md) |  | harmonyos, arkts, arkui, svg, image, rasterization, visual-testing |
| solved | 2026-11-18 | [macOS 同开 Tailscale DNS 与代理隧道时默认 DNS 超时，模拟器和命令行工具解析失败](issues/common/2026-11-18-tailscale-dns-vpn-conflict-emulator-dns.md) |  | dns, tailscale, magicdns, shadowrocket, vpn, tun, emulator, slirp, harmonyos, gh, cli, macos |
| workaround | 2026-11-18 | [打包 LibreOffice 导出中日文缺字 显式提供 Noto CJK 字体后恢复](issues/common/2026-11-18-libreoffice-headless-cjk-fonts.md) |  | libreoffice, headless, docx, cjk, fonts, fontconfig |
| solved | 2026-11-18 | [鸿蒙 AVSession setAVPlaybackState 传 speed: 0 报 401 invalid parameters，播控中心暂停图标不切换](issues/common/2026-11-18-avsession-playback-state-speed-zero-401.md) |  | harmonyos, arkts, avsession, avplaybackstate, playback-state, media-controls, control-center, background-audio |
| solved | 2026-11-18 | [鸿蒙 AVPlayer 退后台即被系统暂停（StateChangeReason.BACKGROUND）：未接入 AVSession](issues/common/2026-11-18-avplayer-background-pause-without-avsession.md) |  | harmonyos, arkts, avplayer, avsession, background-audio, continuous-task, background-running, audio-playback, state-change |
| solved | 2026-11-17 | [XComponent 的 EGL 已透明清屏却仍显示黑色矩形背景](issues/common/2026-11-17-xcomponent-egl-transparent-background.md) |  | harmonyos, arkts, xcomponent, egl, opengl-es, alpha, transparency |
| solved | 2026-11-17 | [Spine 动画被显式打断后混出 entry 仍触发 Complete](issues/common/2026-11-17-spine-mixing-complete-after-interrupt.md) |  | spine, spine-cpp, animation, mixing, callback, lifecycle, cancellation |
| solved | 2026-11-17 | [Spine C++ 骨骼接入 GLES 后上下倒置](issues/common/2026-11-17-spine-gles-y-down-projection.md) |  | spine, spine-cpp, opengl-es, projection, coordinates, y-down, harmonyos |
| solved | 2026-11-17 | [PixelMap 读回 RGBA 时混用内部 stride 导致缓冲区布局不一致](issues/common/2026-11-17-pixelmap-readback-packed-row-stride.md) |  | harmonyos, arkts, imagekit, pixelmap, stride, rgba, opengl-es |
| solved | 2026-11-17 | [DevEco 命令行 ohpm / hvigorw 只从 PATH 或 NODE&#95;HOME 找 node，系统另装的 node 会掩盖配置缺失](issues/common/2026-11-17-deveco-cli-node-from-path.md) |  | harmonyos, deveco, ohpm, hvigor, nodejs, path, node-home, cli, build |
| workaround | 2026-11-16 | [FFmpeg 9 未显式指定 movie timescale 时 MP4 章节异常](issues/common/2026-11-16-ffmpeg-mp4-chapter-timescale.md) |  | ffmpeg, mp4, chapters, timescale, remux |
| solved | 2026-11-16 | [Blender 循环单帧渲染重复开销过高，改用连续动画渲染](issues/common/2026-11-16-blender-animation-render-engine-reuse.md) |  | blender, eevee, animation, render, performance |
| solved | 2026-11-13 | [Blender 缓存关键帧 RNA 引用后删除导致重复烘焙报错](issues/common/2026-11-13-blender-keyframe-rna-removal-rebake.md) |  | blender, python, fcurve, keyframe, rna, animation |
| workaround | 2026-11-13 | [Blender Audaspace Sound.write 重采样导出末尾多出非静音样本](issues/common/2026-11-13-blender-audaspace-write-tail-samples.md) |  | blender, audaspace, audio, resampling, pcm, sample-count |
| workaround | 2026-11-11 | [Tailscale 阻断云内 DNS 回包：用 systemd 为单个服务隔离解析配置](issues/common/2026-11-11-tailscale-systemd-service-dns.md) | backend | tailscale, systemd, dns, cgnat, resolv-conf, mount-namespace, unknown-host, rds |
| solved | 2026-11-11 | [飞书多维表格字段改型后查找引用条件失效，需重新绑定单选选项](issues/common/2026-11-11-feishu-field-type-lookup-rebind.md) | web | feishu, bitable, field-type, lookup, single-select, view-filter |
| solved | 2026-11-06 | [飞书多维表格单选筛选未知选项返回 1254018 InvalidFilter](issues/common/2026-11-06-feishu-single-select-unknown-option-filter.md) | backend | feishu, bitable, single-select, filter, invalid-filter, metadata, mock-testing |
| solved | 2026-11-04 | [App Store 查询接口 itunes.apple.com/lookup 偶发返回 0 条：CDN 节点缓存了空结果](issues/common/2026-11-04-itunes-lookup-cdn-cached-empty-result.md) | ios | itunes-lookup, app-store, version-check, update-prompt, cdn, akamai, cache-busting |
| solved | 2026-10-26 | [Debug 包连测试环境、Release 包连生产环境：真机上的后端业务报错在模拟器复现不出来](issues/common/2026-10-26-debug-release-different-backend-env.md) | ios, android | environment, base-url, debug, release, build-config, backend, code-600, simulator, real-device, testflight |
| solved | 2026-09-28 | [飞书自建应用换 App ID 后 CLI 全线 99991672 / 91403 / open&#95;id cross app：scope、open&#95;id、资源授权都按应用隔离](issues/common/2026-09-28-feishu-app-switch-breaks-scopes-openid-resources.md) | backend | feishu, lark, permission, scope, open-id, app-id, bitable, calendar, drive, lark-cli |
| solved | 2026-09-21 | [飞书开放平台按邮箱给个人账号授权文档返回 1063001，需按手机号换 open&#95;id](issues/common/2026-09-21-feishu-share-email-invalid-use-openid.md) | backend | feishu, lark, permission, open-id, tenant-access-token, bitable, docx |
| solved | 2026-09-08 | [zsh 中 echo ====X==== 分隔横幅触发 =cmd 展开并中断整条命令](issues/common/2026-09-08-zsh-echo-equals-banner-not-found.md) |  | zsh, shell, claude-code, echo, equals-expansion |

## java

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| solved | 2026-11-12 | [Apple 真实续订 signedDate 可早于 purchaseDate，跨字段顺序校验会误拒可信交易](issues/java/2026-11-12-appstore-renewal-signeddate-before-purchase.md) | backend | storekit, app-store-server-api, jws, signed-date, purchase-date, timestamp-validation |
| solved | 2026-11-10 | [Jackson 静默修正非法日期并截断整数入参的小数](issues/java/2026-11-10-jackson-date-integer-coercion.md) | backend | jackson, json, validation, localdate, coercion, regression-test |

## kotlin

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| solved | 2026-11-09 | [Android 17 隐式回环配置会绕过全局明文禁用](issues/kotlin/2026-11-09-android17-localhost-cleartext-exception.md) | android | android17, network-security-config, cleartext, localhost, loopback, ipv6, okhttp, instrumentation |
| workaround | 2026-11-05 | [华为 AGC 插件 agcp 接入 Kotlin DSL 安卓工程：版本不兼容、配置缓存报错、json 缺包名](issues/kotlin/2026-11-05-huawei-agcp-kotlin-dsl-pitfalls.md) | android | huawei, agconnect, agcp, gradle, configuration-cache, kotlin-dsl, version-catalog, r8, resource-shrinking |
| open | 2026-11-04 | [安卓设备解不了 4K H.264：ExoPlayer 只有 4K 素材报加载失败，其它分辨率正常](issues/kotlin/2026-11-04-android-4k-h264-decode-unsupported.md) | android | exoplayer, media3, mediacodec, h264, avc, 4k, decoder, video-resolution, android-tablet, transcode |
| solved | 2026-10-27 | [模拟器测 Compose NavHost predictive back：动画时长放大后预览不动、慢速注入手势被系统取消](issues/kotlin/2026-10-27-compose-predictive-back-emulator-test-pitfalls.md) | android | compose, navigation-compose, predictive-back, animator-duration-scale, emulator, adb, input-swipe, walkthrough |
| solved | 2026-10-26 | [Compose 子元素要溢出父容器时 height() 被父约束压扁：改用 wrapContentHeight(unbounded = true)](issues/kotlin/2026-10-26-compose-overflow-child-height-clamped.md) | android | compose, layout, constraints, overflow, wrapcontentheight, unbounded, zstack, swiftui-port |
| solved | 2026-10-26 | [Compose GenericShape 多段子路径绕向不一致：NonZero 填充下交叠区被挖空](issues/kotlin/2026-10-26-compose-genericshape-subpath-winding-hole.md) | android | compose, path, genericshape, winding, nonzero, addroundrect, swiftui-port, shape |
| solved | 2026-10-23 | [VectorDrawable 单条 pathData 超过 32,767 字节：编译不报错，运行时 PathParser 读串崩溃](issues/kotlin/2026-10-23-vectordrawable-pathdata-32k-limit.md) | android | vectordrawable, pathdata, aapt2, resources, string-pool, compose, svg, figma |
| workaround | 2026-10-23 | [Compose lint 的 ModifierDeclarationDetector 遇到返回 Modifier 的扩展函数 NoClassDefFoundError，整个 lint 任务失败](issues/kotlin/2026-10-23-compose-lint-modifier-declaration-detector-crash.md) | android | lint, compose, modifier, agp, androidx, modifier-declaration-detector |
| open | 2026-10-12 | [ExoPlayer 播放 MP4 从中间位置起播很慢：moov 在文件末尾 + 音视频错位存放导致反复重连](issues/kotlin/2026-10-12-exoplayer-mp4-slow-mid-position-start.md) | android | exoplayer, media3, mp4, moov, faststart, seek, resume, progressive, range-request, cdn |
| solved | 2026-10-10 | [腾讯智聆口语评测 Android SDK 自定义数据源回放整段 PCM 时与建连竞态，音频被静默丢弃导致超时](issues/kotlin/2026-10-10-tencent-soe-buffer-source-race.md) | android | tencent-cloud, soe, speech-evaluation, websocket, okhttp, race-condition, audio, timeout, rate-limit, streaming |
| solved | 2026-10-10 | [OkHttp WebSocket 服务端先关连接时只回调 onClosing，只在 onClosed 里收尾会一直挂到超时](issues/kotlin/2026-10-10-okhttp-websocket-peer-close-no-onclosed.md) | android, backend | okhttp, websocket, close-frame, callback, timeout, hang |
| solved | 2026-10-09 | [Android SoundPool 播长音效被截掉结尾（单段解码上限约 1MB）](issues/kotlin/2026-10-09-soundpool-long-sample-truncated.md) | android | android, soundpool, mediaplayer, audio, sound-effect, truncation |
| solved | 2026-10-06 | [Compose AnimatedContent 不向外转发子项的文字基线：旁边 alignByBaseline 的单位在内容更新后跳到数字顶边](issues/kotlin/2026-10-06-compose-animatedcontent-drops-baseline.md) | android | compose, animatedcontent, baseline, alignbybaseline, alignment-line, firstbaseline, text, animation |
| solved | 2026-10-05 | [Compose 照抄 SwiftUI 文字框左上角坐标，字会偏下：按首行基线对齐](issues/kotlin/2026-10-05-compose-text-baseline-match-swiftui.md) | android, ios | compose, swiftui, text, baseline, line-height, port, fixed-canvas, typography |
| solved | 2026-09-18 | [Compose ModalBottomSheet 是独立窗口，会盖住 Activity 窗口内的叠层页面](issues/kotlin/2026-09-18-compose-modal-bottom-sheet-covers-in-window-overlay.md) | android | compose, material3, modal-bottom-sheet, window, z-order, overlay, ime |

## swift

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| solved | 2026-11-24 | [SwiftUI 静止按压响应慢：从原始触摸时间戳定位手势延迟](issues/swift/2026-11-24-stationary-press-gesture-latency.md) | ios | swiftui, uikit, drag-gesture, touch-latency, xcuitest |
| solved | 2026-11-17 | [XCUITest 权限弹框等待耗尽迟到结果窗口，导致取消测试误报](issues/swift/2026-11-17-xcuitest-cancellation-window-permission-wait.md) | ios | xcuitest, xctest, cancellation, permission, timeout, race-condition, test-timing |
| workaround | 2026-11-13 | [Xcode UI 测试通过后等待模拟器诊断，xcresult 无法完成归档](issues/swift/2026-11-13-xcodebuild-simulator-diagnostics-finalization.md) | ios | xcodebuild, xcuitest, simulator, xcresult, diagnostics, sysdiagnose |
| solved | 2026-11-12 | [SwiftUI 单参数 onChange 回读旧 scenePhase，导致前后台状态反转](issues/swift/2026-11-12-swiftui-onchange-old-phase-capture.md) | ios | swiftui, onchange, scenephase, lifecycle, stale-capture |
| workaround | 2026-11-12 | [SwiftUI 相机黑屏的全屏呈现修复与草稿生命周期保护](issues/swift/2026-11-12-swiftui-camera-fullscreen-draft-lifecycle.md) | ios | swiftui, uikit, camera, fullscreen, view-lifecycle, draft-state |
| solved | 2026-11-12 | [前台到期刷新不能在有限次重试后永久停止](issues/swift/2026-11-12-foreground-expiry-capped-backoff.md) | ios | swiftui, concurrency, expiry, retry, backoff, account-scope |
| solved | 2026-11-12 | [同账号异步旧响应覆盖新权益与配额，需要发布 revision 与账号代际双重检查](issues/swift/2026-11-12-async-state-stale-result-ordering.md) | ios | async, revision, race-condition, entitlement, quota, account-scope |
| solved | 2026-11-11 | [SwiftUI 启动时账号已就绪但 onChange 尚未更新，误清同作用域事件提示](issues/swift/2026-11-11-swiftui-bootstrap-notice-account-scope-race.md) | ios | swiftui, onchange, bootstrap, async, account-scope, notice, race-condition |
| solved | 2026-11-10 | [ISO8601DateFormatter 宽松解析尾串：诊断导出需重新格式化时间戳](issues/swift/2026-11-10-iso8601-trailing-text-canonicalization.md) | ios | iso8601, foundation, timestamp, parsing, canonicalization, diagnostic-logs, privacy |
| solved | 2026-11-10 | [iOS 15/16 的原始中文资源 URL 解析失败，导致图片空白或音频被当作未配置](issues/swift/2026-11-10-ios15-unicode-resource-url-encoding.md) | ios | ios15, foundation, url, unicode, percent-encoding, cfurl, kingfisher |
| solved | 2026-11-10 | [SwiftUI 应用降低到 iOS 15 时要同时回退异步等待和页面效果](issues/swift/2026-11-10-ios15-swiftui-concurrency-backdeployment.md) | ios | ios15, back-deployment, swiftui, task-sleep, cancellation, availability |
| workaround | 2026-11-10 | [新 Xcode 可部署旧 iOS 却无法操作真机，XCTest 还需匹配旧运行库](issues/swift/2026-11-10-ios15-legacy-xctest-device-support.md) | ios | xcode, ios15, device-support, xcuitest, webdriveragent, usbmux, mach-o |
| solved | 2026-11-10 | [Release 真机安装需匹配开发签名权限，不能用容器路径不变验收升级](issues/swift/2026-11-10-ios-release-development-signing-validation.md) | ios | ios, release, codesign, provisioning, get-task-allow, keychain, data-container |
| solved | 2026-11-06 | [MetricKit 调用栈只有地址，借同芯片同系统版本设备的 DeviceSupport 符号用 atos 还原](issues/swift/2026-11-06-symbolicate-with-other-device-symbols.md) | ios | metrickit, symbolication, atos, dsym, device-support, crash-reporting |
| workaround | 2026-11-06 | [MetricKit 崩溃诊断拿不到 Objective-C 异常原文（exceptionReason 恒为空）](issues/swift/2026-11-06-metrickit-crash-exception-reason-empty.md) | ios | metrickit, crash-reporting, nsexception, diagnostics, ios27 |
| solved | 2026-10-16 | [SwiftUI ZStack 里垫一层整屏 contentShape + onTapGesture 后，叠在上面的小 Button 点不到（正中也不响应），命中区撑到 44×30 才行](issues/swift/2026-10-16-fullscreen-tap-layer-steals-small-button-taps.md) | ios | swiftui, button, hit-testing, contentshape, tap-gesture, zstack, keyboard-dismiss, xcuitest, touch-target |
| solved | 2026-10-16 | [AVPlayer seek 到未缓冲处期间周期时间观察者继续报旧位置，自绘进度条退回再跳](issues/swift/2026-10-16-avplayer-seek-observer-reports-old-time.md) | ios | avplayer, avfoundation, seek, periodic-time-observer, progress-bar, swiftui |
| solved | 2026-10-14 | [Debug 构建硬编码的调试 token 过期后，公开接口（发码 / 登录）也返回 401](issues/swift/2026-10-14-debug-hardcoded-token-public-endpoint-401.md) | ios | auth, 401, authorization-header, debug, hardcoded-token, urlsession, spring |
| solved | 2026-10-09 | [SwiftUI 对 ignoresSafeArea 的 GeometryReader 容器整体 offset 做键盘避让，容器被拉高重新居中，上移量只生效一半](issues/swift/2026-10-09-swiftui-offset-safe-area-container-half-lift.md) | ios | swiftui, keyboard, keyboard-avoidance, offset, geometryreader, ignoressafearea, safe-area, scaleeffect |
| solved | 2026-10-09 | [SwiftUI 给全部按钮统一加行为（点击音）时，没写 buttonStyle 的默认样式按钮被漏掉](issues/swift/2026-10-09-swiftui-global-button-style-misses-default.md) | ios | swiftui, button, buttonstyle, primitivebuttonstyle, sound-effect, audit, code-review |
| workaround | 2026-10-09 | [iPad 模拟器浮动键盘开着时，XCUITest 点页面按钮第一下被吞掉、动作不触发](issues/swift/2026-10-09-simulator-floating-keyboard-swallows-tap.md) | ios | xcuitest, ios-simulator, ipad, keyboard, floating-keyboard, ui-testing, tap |
| solved | 2026-09-21 | [SwiftUI .id(x).onAppear：只换 id 时挂在 .id 外层的 onAppear 不再触发](issues/swift/2026-09-21-swiftui-onappear-outside-id-not-refired.md) | ios | swiftui, id, identity, onappear, task, side-effect, prefetch, cache-hit, autoplay |
| solved | 2026-09-20 | [SwiftUI 方向可变的横滑换页 transition：.transition 挂在 .id 外层，方向状态与 id 同一次更新即可正确翻转](issues/swift/2026-09-20-swiftui-directional-transition-outside-id.md) | ios | swiftui, transition, asymmetric, move-edge, id, identity, animation, paging, direction |
| solved | 2026-09-17 | [SwiftUI 网络图片优先用 Kingfisher：AsyncImage 无磁盘缓存、无失败占位与取消](issues/swift/2026-09-17-swiftui-asyncimage-no-disk-cache-prefer-kingfisher.md) | ios | swiftui, asyncimage, kingfisher, image-cache, network-image, spm, xcodegen, placeholder |
| solved | 2026-09-17 | [SwiftUI 分层绘制的按钮用 .plain 样式按下出现重影](issues/swift/2026-09-17-plain-button-style-ghosts-layered-label.md) | ios | swiftui, button, buttonstyle, plain, opacity, ghosting |
| solved | 2026-09-15 | [SwiftUI 动画中途用 .id 重建子视图会和父容器动画脱节（常驻底部弹窗快速重开时白底先到、内容慢半拍）](issues/swift/2026-09-15-swiftui-id-reidentify-during-animation-desync.md) | ios | swiftui, id, identity, animation, offset, bottom-sheet, state-reset |
| solved | 2026-09-14 | [SwiftUI ZStack 里 if + transition 的自绘弹层关闭时瞬间消失（移除时掉层被盖住），需要 zIndex](issues/swift/2026-09-14-swiftui-zstack-removal-transition-hidden.md) | ios | swiftui, zstack, transition, zindex, animation, bottom-sheet, overlay |
| solved | 2026-09-14 | [SwiftUI clipShape/clipped 不裁命中区：溢出裁剪框的装饰图在 ZStack 里吞掉遮罩和按钮的点击](issues/swift/2026-09-14-swiftui-clipshape-hit-testing-overflow.md) | ios | swiftui, clipshape, contentshape, hit-testing, zstack, offset, overlay, tap-gesture |
| solved | 2026-09-10 | [navigationDestination(isPresented:) 绑派生 Binding 导致 pop 后再 push 一页空白页](issues/swift/2026-09-10-navigation-destination-derived-binding-phantom-push.md) | ios | swiftui, navigationstack, navigationdestination, binding, state, pop, flash |
| solved | 2026-09-08 | [模拟器 Keychain 中的 mock token 跨构建残留导致 live 构建 401 登出](issues/swift/2026-09-08-simulator-keychain-token-persists.md) | ios | simulator, keychain, mock, auth, 401, simctl |
| solved | 2026-09-08 | [#Preview 引用 #if DEBUG 符号导致 Release 构建失败](issues/swift/2026-09-08-preview-debug-only-symbol-release-build.md) | ios | swiftui, preview, release-build, xcodebuild, debug-macro |
| solved | 2026-09-08 | [NavigationLink destination 视图的 init 随父视图每次 body 求值重复执行](issues/swift/2026-09-08-navigationlink-destination-eager-init.md) | ios | swiftui, navigationlink, performance, main-thread, state, disk-io |

## web

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| solved | 2026-12-30 | [@napi-rs/canvas 加载含 SVG 元数据的 PNG 时误报 Invalid SVG image](issues/web/2026-12-30-canvas-png-metadata-svg-misclassification.md) | backend | nodejs, napi-rs-canvas, loadimage, png, svg, cabx, metadata, sharp, imagedata, video-export |
| solved | 2026-12-29 | [Playwright 检测页面过渡时被上次点击的动画干扰](issues/web/2026-12-29-playwright-isolate-transition-animations.md) | web, h5 | playwright, web-animations, getanimations, transition, flaky-test |
| solved | 2026-12-29 | [Web Animations 弹窗展开途中返回时先跳到最大高度](issues/web/2026-12-29-dialog-animation-reversal.md) | web, h5 | web-animations, dialog, interruption, vue, playwright |
| solved | 2026-12-28 | [Playwright 模拟时钟下首次测量元素位置偶尔发生亚像素偏移](issues/web/2026-12-28-playwright-clock-resize-observer.md) | web | playwright, resize-observer, web-fonts, layout, clock, flaky-test |
| solved | 2026-12-28 | [小屏原生 dialog 打开时自动滚到末尾，标题和开头不可见](issues/web/2026-12-28-dialog-initial-focus-scroll.md) | web, h5 | dialog, showmodal, focus, scroll, accessibility, playwright |
| solved | 2026-12-28 | [Canvas 角色切换动作时衣服变色或身形跳变](issues/web/2026-12-28-canvas-sprite-arm-overlay.md) | web | canvas, sprite-sheet, clip-path, compositing, animation, hidpi |
| solved | 2026-12-28 | [Canvas 分层动画抬臂时肩线出现尖角，袖子接缝像贴片](issues/web/2026-12-28-canvas-shoulder-seam-continuity.md) | web | canvas, character-animation, shoulder, seam, bezier, compositing, regression-test |
| solved | 2026-12-27 | [Canvas 放大精灵图时相邻帧渗入透明区域](issues/web/2026-12-27-canvas-sprite-atlas-bleed.md) | web | canvas, drawimage, sprite-sheet, texture-bleeding, hidpi, alpha |

## wechat-mp

| 状态 | 日期 | 标题 | 端 | 标签 |
|---|---|---|---|---|
| solved | 2026-11-12 | [开发者工具基础库清单获取失败，WAServiceMainContext.js 加载返回 500](issues/wechat-mp/2026-11-12-devtools-vendor-script-http-500.md) | wechat | devtools, sdk, initialization, http-500, authentication, metadata, cache, signature |
| workaround | 2026-10-21 | [开发者工具灰度基础库启动报 PageTypeById undefined](issues/wechat-mp/2026-10-21-gray-sdk-page-type-initialization.md) | wechat | devtools, sdk, initialization, worktree, configuration |
| solved | 2026-10-20 | [异步登录后恢复操作误用目标，取消登录无法退出编辑面板](issues/wechat-mp/2026-10-20-phone-login-operation-resume-races.md) | wechat | auth, async, account-merge, resume, cancellation, lifecycle, bottom-sheet |
| solved | 2026-10-20 | [组件 WXSS 禁用态属性选择器警告与基础库样式优先级覆盖](issues/wechat-mp/2026-10-20-component-disabled-selector-specificity.md) | wechat | wxss, custom-component, attribute-selector, disabled, specificity, wcsc |
| solved | 2026-10-20 | [账号恢复失败后跳转登录入口导致自动重登循环](issues/wechat-mp/2026-10-20-auth-recovery-navigation-loop.md) | wechat | auth, session, 401, recovery, navigation, retry, promise |
| solved | 2026-10-20 | [账号门禁拦截内部清理回调，导航失败后计时和音频仍运行](issues/wechat-mp/2026-10-20-auth-gate-resource-cleanup.md) | wechat | auth, lifecycle, cleanup, navigation, timer, audio, observer |
| solved | 2026-10-05 | [自定义 tabBar 盖在页面弹层之上，z-index 再大也盖不住](issues/wechat-mp/2026-10-05-custom-tab-bar-above-page-overlay.md) | wechat | custom-tab-bar, tabbar, z-index, overlay, bottom-sheet |
| solved | 2026-10-03 | [rpx 向下取整成整数 px，按盒子拉伸的 SVG 背景图被等比缩小、两端图形往里挪](issues/wechat-mp/2026-10-03-rpx-floor-shrinks-stretched-svg-background.md) | wechat | rpx, wxss, svg, data-uri, background-size, preserveaspectratio, pixel-rounding, layout, flex, columns |
| solved | 2026-09-11 | [iOS 微信 RecorderManager 录的 mp3 末尾是残帧、wav 长度字段错误，严格校验的服务端 400](issues/wechat-mp/2026-09-11-ios-recorder-mp3-partial-last-frame.md) | wechat, ios | recorder-manager, getrecordermanager, mp3, wav, uploadfile, asr, audio-validation, ios |
| solved | 2026-09-11 | [开发者工具模拟器 RecorderManager 录出的 mp3 / wav 实际是 WebM，服务端按内容校验必失败](issues/wechat-mp/2026-09-11-devtools-recorder-outputs-webm.md) | wechat | devtools, simulator, recorder-manager, getrecordermanager, uploadfile, webm, mp3, asr |
