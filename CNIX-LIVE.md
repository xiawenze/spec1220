# CNIX 订阅（6 家面板 / 218 节点）真测报告

- 生成: 2026-12-22 · 测试内核 mihomo v1.19.2 · 真测 `GET /proxies/{name}/delay` (gstatic 204, 5s)
- 域名版 219 条 → **活 201/219**
- 域名的私有 DNS = `8.211.179.140`（本订阅已内置，导入即用）

## 各家活率

| 机场 | 活/总 |
|---|---|
| U1S1 | 50/54 |
| 极连云 | 15/15 |
| 飞猫云 | 16/17 |
| 全球云 | 17/17 |
| FlyV | 49/60 |
| 光速云 | 54/56 |

## 最快 10 条 (ms)

| 节点 | 延迟 |
|---|---|
| FlyV|新加坡01 | 362 |
| 飞猫云|ss-JP-日本中级-IEPL01 | 438 |
| U1S1|香港-09 | 439 |
| FlyV|香港02 | 441 |
| U1S1|香港-16 | 444 |
| 光速云|🇭🇰香港三号专线04 | 455 |
| U1S1|香港-12 | 458 |
| 光速云|🇸🇬新加坡一号专线01 | 459 |
| FlyV|香港01 | 475 |
| U1S1|香港-18 | 475 |

## 原始面板订阅（最正宗，自带域名+DNS，单条长期用）

```
U1S1  : http://8.216.63.65:8000/api/v1/client/subscribe?token=000026253830239f36177c47b2cd11ed&flag=clashmeta
极连云   : https://sublink02.gsysubweb.link/api/v1/client/subscribe?token=00fd9f4a6f3a1ae14c354859f59660e5&flag=clashmeta
飞猫云   : https://sublink01.flycatyun.cc/api/v1/client/subscribe?token=14000bcea46be8501e2825034ed15408&flag=clashmeta
全球云   : https://api.globalcloud.cc/api/v1/client/subscribe?token=1f2909ced39d02467832420a471e5747&flag=clashmeta
FlyV  : https://api-one.fvsupapi.xyz/api/v1/client/subscribe?token=2735a48fe81fd01d18ab338a5480b80a&flag=clashmeta
光速云   : https://api1.lightspeed.lat/api/v1/client/subscribe?token=7440a32d46aec33c68647e8c7e0cc324&flag=clashmeta
```

## 客户端
- 能用: Shadowrocket(小火箭) / Loon / Clash Verge Rev / Mihomo Party / Stash / Karing / NekoBox / v2rayN / sing-box / Surge 5
- 圈X(Quantumult X): v1.5.5+ 起已支持 VLESS/REALITY/XTLS-Vision，见 QX-README.md（Hysteria2/TUIC 仍不支持）

## 已知坑（本包上游问题，报告给主人）
1. 原包 clash.yaml 里部分 `short-id` 未加引号（如 `31e3`），mihomo 的 YAML 解析会把它当**科学计数法浮点数** → 报 `invalid REALITY short ID` 直接 fatal。本订阅已全部强制加引号修好。
2. 域名版 yaml 实际**没带 dns 段**（README 说“已内置DNS”与文件不符）→ 需自己补 `dns.nameserver: 8.211.179.140`。本订阅已补。
3. IP 版会过期：IP 版同批 219 条真测只活 67/219（入口 IP 已轮换），域名版 201/219。**用域名版**。
4. 原始面板直拉（从本机出口）：飞猫云 200/20 节点 ✓、FlyV 200/60 ✓；U1S1 404、极连云 403、光速云 403、全球云 502（疑似面板对出口 IP/区域限制或抖动）。节点集已提前抽出并实测，不受影响。
