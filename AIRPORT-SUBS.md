# 机场订阅 · 一家机场一条（逐条验活）· 2026-12-22 15:00

候选 581 条 → 241 条有节点 → 按机场去重 → **付费 10 家 / 无账本 7 家** 还有活节点。每条都能单独导入，不合并。

## 付费机场

| # | 机场 | 节点 | **活** | 最快 | 剩余流量 | 备注 | 订阅链接 |
|---|---|---|---|---|---|---|---|
| 1 | 4核24G-日本家宽 | 74 | **26** | 801 ms | 9958.1 GB |  | `https://sub.yuanxingwumudi.cv/oosaka/e04682539360b82fc6bcaebe01cfa0fe` |
| 2 | 飞鸟网络代理 | 20 | **20** | 167 ms | — |  | `http://43.163.217.175:81/api/v1/client/subscribe?token=6cc3890bffb657ddb6240885e0c20d26` |
| 3 | 🎬 国际媒体 | 8 | **6** | 484 ms | 102400.0 GB |  | `https://korea-sub.still-fit.top/sub/korea-vip.yaml` |
| 4 | 🛡️ 容灾备用 | 6 | **6** | 1375 ms | 10000.0 GB |  | `http://218.244.155.18:8090/clash.yaml` |
| 5 | V2Board | 6 | **5** | 191 ms | — |  | `http://45.88.223.110/api/v1/client/subscribe?token=3665115bf1feb2fa93c03c46680a3464` |
| 6 | VIPPI-Auto | 8 | **4** | 371 ms | 102400.0 GB |  | `https://sgp.vippisystem.it:2053/s` |
| 7 | 青城-HK-8443-WS | 3 | **2** | 268 ms | 1000.0 GB |  | `http://150.40.180.223:8080/sub/c28c1aa11ecad0b325326d6e` |
| 8 | 内部使用 | 12 | **2** | 560 ms | — |  | `http://43.239.249.153:5000/api/v1/client/subscribe?token=5cd60deb26517fbc6657910dafcd333f` |
| 9 | 🐟 漏网之鱼 | 3 | **2** | 1136 ms | 1587.9 GB |  | `https://192-3-185-7.sslip.io/s/vless888?format=clash` |
| 10 | IPLC.APP | 143 | 测不了 | — | 2320.5 GB | 143 节点全是 anytls，本机 mihomo v1.19.2 不支持，需 mihomo≥1.19.5/sing-box | `https://mysub.cc/subscribe/36482/BUY8XBlo8G/all/` |

## 无账本（自建/直出）

| # | 机场 | 节点 | **活** | 最快 | 订阅链接 |
|---|---|---|---|---|---|
| 1 | shadowsocks-2174909885 | 1468 | **1379** | 175 ms | `http://217.15.160.60:8080` |
| 2 | 前置-机场 | 155 | **35** | 532 ms | `http://ai01.teleapi.top/s/OLOrWSqrD6RT` |
| 3 | 外贸助手 | 20 | **15** | 632 ms | `https://sub.lemuru.top/s/8nYTva9s` |
| 4 | Nexus(merlion) | 12 | **9** | 1019 ms | `http://oracle.merlion24.kdns.fr/clash.yaml` |
| 5 | SG-SS-1手机 | 7 | **6** | 278 ms | `https://vpn.jiangziyang.com/sub/clash` |
| 6 | 🇯🇵 日本Hy2-主用 | 5 | **3** | 252 ms | `http://47.82.71.53:28080/clash.yaml` |
| 7 | PROXY | 1 | **1** | 709 ms | `http://216.167.99.150:80/sub/ac5a3b87243d6babe9f0ddb0d0af1a87` |

## 说明

- 判付费：响应头 `subscription-userinfo` 带 total/expire；免费/公益/公开聚合（public/gift/free）已剔除
- 各家「活」是同一轮（同一出口、同一时间点）mihomo v1.19.2 真测的结果，`节点` 是订阅里实际解析出的节点数
- 同一机场有多个 token 的，表里只留活最多/最快的那条（变体数见「变体」列，实际后台有 130+ 条同面板 token）
