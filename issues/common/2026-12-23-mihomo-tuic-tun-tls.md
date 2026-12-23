---
title: "macOS 上 Mihomo 测试 TUIC v5 超时，切换出站网卡后出现 x509 名称不匹配"
stack: "common"
platform: []
versions: ["macOS 27.2.1", "Mihomo v1.19.34", "TUIC v5"]
tags: [macos, mihomo, tuic, tun, quic, tls, x509, certificate-pinning]
project: "通用网络排障"
status: workaround
date: "2026-12-23"
---

## 现象

macOS 上已有客户端开启 TUN。另起 Mihomo 进程测试一个 TUIC v5 节点时，`mihomo -t` 通过，但 HTTPS 请求失败。按顺序只改一个条件，得到以下结果。

| 测试条件 | 观察结果 |
| --- | --- |
| 测试进程按系统路由连接节点 | 到节点的路由经过 `utun`，Mihomo 报 `context deadline exceeded` |
| 仅给测试节点指定实际联网网卡 | QUIC 握手进入证书校验，出现 `x509` 名称不匹配 |
| 保持同一网卡，固定当前叶证书的 SHA-256 指纹 | 通过该节点请求连通性测试页，收到预期的 HTTP 204 |
| 只把指纹改为不匹配的测试值 | 连接因证书校验失败而被拒绝 |

## 原因

配置能解析，仍需分别验证出站路径和 TLS 身份校验。独立测试进程的流量可能再次进入已有 TUN。本例更换出站网卡后超时消失，具体丢包位置未确定，单凭 `utun` 路由不能断定发生了环路。

服务器提供的证书未覆盖配置中要校验的主机名。更换网卡使测试能够到达握手阶段，暴露了这个独立问题。

## 解决方案

1. **隔离测试。** 使用单独的配置目录和仅监听回环地址的测试端口，关闭测试进程的 TUN。只保留待测节点，让测试请求明确经过该节点。先执行 `mihomo -t -d "$TEST_DIR" -f "$TEST_DIR/config.yaml"`，再实际发起 HTTPS 请求，检查内核日志中的出站节点和失败阶段。
2. **对比路由。** 把 `NODE_IP` 设为节点实际连接的 IP，在本机执行 `route -n get "$NODE_IP" | awk '/interface:/ {print $2}'`。如果显示虚拟网卡，可用 `scutil --nwi` 核对当前联网接口。在允许直连测试的环境中，仅在测试节点临时设置 `interface-name`，重试同一个请求。正式客户端接管后移除临时绑定，再验证一次，避免换网后失效。
3. **核对身份。** 优先向服务商核实 `sni`、证书所含的域名和信任链。能修正域名或证书时，恢复正常的证书链及主机名校验。如果服务端使用固定证书，可在确认来源后用 `fingerprint` 固定叶证书完整 DER 的 SHA-256 摘要。应核对同一 TUIC 服务在相同 SNI 下经 QUIC 返回的证书，同端口的 TCP 服务可能使用另一张证书。
4. **验证并收尾。** 仅在隔离环境用错误指纹做一次反向测试，确认连接被拒绝。恢复正确配置后，用实际客户端验证节点选择、导入情况和 HTTPS 连通性。不要把测试网卡名或错误指纹留在正式配置中。

**信任边界**　本例采用首次连接时取得的叶证书指纹，未通过独立渠道核实服务端身份。错误指纹被拒绝只能证明固定机制生效。按 Mihomo 的校验规则，匹配叶证书指纹后不再额外核验域名和证书链。换证时应先独立核实新指纹，避免直接关闭证书校验。

## 相关链接

- [Mihomo 出站接口配置](https://wiki.metacubex.one/config/proxies/#interface-name)
- [Mihomo TUIC 节点字段](https://wiki.metacubex.one/config/proxies/tuic/)
- [Mihomo TLS 指纹的校验规则](https://wiki.metacubex.one/config/proxies/tls/#fingerprint)
