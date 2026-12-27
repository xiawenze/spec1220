# CNIX 订阅 复查报告（2026-12-27 复测）

- 上次交付：2026-12-22 · 本次复查：2026-12-27 18:2x–18:3x · 出口走代理（73.51.0.102，非家宽）
- 方法：`GET /proxies/{name}/delay`（gstatic 204，5s，8 并发），域名版节点 + 私有 DNS `8.211.179.140`
- **域名版 219 条：12-22 活 201 → 12-27 活 187**（两轮都活 176，掉了 25 条）

## 各家活率变化（域名版 219 条里）

| 机场 | 12-22 | 12-27 | 变化 |
|---|---|---|---|
| U1S1 | 50 | 51 | → 稳 |
| 极连云 | 15 | 14 | → 稳 |
| 飞猫云 | 16 | **9** | ↓ 掉一半 |
| 全球云 | 17 | **1** | ↓↓ 崩了 |
| FlyV | 49 | **59** | ↑ 反涨 |
| 光速云 | 54 | 53 | → 稳 |
| **合计** | **201** | **187** | ↓ 14 |

## 原始面板订阅本身还通不通（12-27 实测）

| 机场 | HTTP | 到期 | 剩余流量 | 订阅里节点数 |
|---|---|---|---|---|
| U1S1 | 200 | 2027-10-10 | 59.7 GB | 57 |
| 极连云 sublink02 | 200 | 2027-12-16 | 69.0 GB | 18 |
| 飞猫云 | 200 | 2027-01-14 | 146.2 GB | 20 |
| 全球云 | 200 | — | — | **0（空订阅）** |
| FlyV | 200 | 2027-11-16 | 63.2 GB | 60 |
| 光速云 api1 | 200 | 2027-11-05 | 68.4 GB | 60 |

> 面板**全部 HTTP 200**（12-22 时 U1S1=404/极连云=403/光速云=403/全球云=502，现在都通了）；但**全球云下发的订阅是空的**。

## 现在最快的一批（12-27）

`U1S1|新加坡-07` 436ms · `U1S1|新加坡-03` 461ms · `U1S1|新加坡-08` 470ms · `U1S1|新加坡-01` 480ms · `FlyV|日本09` 489ms · `FlyV|日本10` 496ms · `U1S1|新加坡-05` 512ms · `飞猫云|ss-JP-日本中级-IEPL01` 541ms

## 本订阅已刷新（同一 URL，内容换成 12-27 的活节点）

- `cnix-live-clash.yaml` —— **187 节点**（原 201）
- `cnix-live-base64.txt` —— 187 条 URI
- `qx-cnix.conf` / `qx-cnix-servers.txt` / `qx-cnix-sub.txt` —— 圈X 版同样刷新到 187 条

## 客户端

- 能用：Shadowrocket(小火箭) / Loon / Clash Verge Rev / Mihomo Party / Stash / Karing / NekoBox / v2rayN / sing-box / Surge 5
- 圈X（Quantumult X）：**v1.5.5+ 支持 VLESS/REALITY/XTLS-Vision**，见 `QX-README.md`（Hysteria2/TUIC 仍不支持）

## 原始面板订阅（复制即用）

```
U1S1  : http://8.216.63.65:8000/api/v1/client/subscribe?token=000026253830239f36177c47b2cd11ed&flag=clashmeta
极连云  : https://sublink02.gsysubweb.link/api/v1/client/subscribe?token=00fd9f4a6f3a1ae14c354859f59660e5&flag=clashmeta
飞猫云  : https://sublink01.flycatyun.cc/api/v1/client/subscribe?token=14000bcea46be8501e2825034ed15408&flag=clashmeta
全球云  : https://api.globalcloud.cc/api/v1/client/subscribe?token=1f2909ced39d02467832420a471e5747&flag=clashmeta
FlyV  : https://api-one.fvsupapi.xyz/api/v1/client/subscribe?token=2735a48fe81fd01d18ab338a5480b80a&flag=clashmeta
光速云  : https://api1.lightspeed.lat/api/v1/client/subscribe?token=7440a32d46aec33c68647e8c7e0cc324&flag=clashmeta
```

## 结论

活着，但**缩水到 187/219**。**FlyV 最值得留着（59/60，还涨了）**，U1S1 / 光速云 / 极连云 都稳；**飞猫云掉一半、全球云基本废（订阅还是空的）**。
