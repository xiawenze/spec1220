# CNIX 出货包 v2（2026-12-23）

## 文件
- `CNIX-v2-clash.yaml`  219 节点 · Clash/Mihomo/Stash/Verge（已内置私有 DNS 8.211.179.140）
- `CNIX-v2-base64.txt`  219 条 URI · 小火箭/v2rayN/NekoBox（base64）
- `CNIX-v2-uri.txt`     219 条明文 URI（可自行拆）
- `CNIX-v2-loon.conf`   Loon 原生行

## 节点构成
- 协议：**100% VLESS + TLS/REALITY + xtls-rprx-vision**
- 来源：本包 6 家面板原始（U1S1/极连云/飞猫云/全球云/FlyV/光速云）+ 现拉存活面板 FlyV(60)
- 已剔除「剩余流量 / 距离下次重置 / 套餐到期」等占位垃圾；按 server+port+uuid 去重

## 面板存活（2026-12-23 实测）
| 面板 | 状态 |
|---|---|
| FlyV `api-one.fvsupapi.xyz` | ✅ 200（60 节点） |
| 飞猫云 `sublink01.flycatyun.cc` | ⚠️ 本次 403（稍后重试） |
| 极连云 `sublink02.gsysubweb.link` | ❌ 403 |
| 光速云 `api1.lightspeed.lat` | ❌ 403 |
| 全球云 `api.globalcloud.cc` | ❌ 502 |
| U1S1 `8.216.63.65:8000` | ❌ 404（**6001 token 因此暂时拉不动**） |

## 用法
- 小火箭：导入 base64 或 clash yaml；用**域名版**时需在 设置→DNS 添加 `8.211.179.140` 并设为「仅使用此 DNS」
- Clash 系：直接导入 `CNIX-v2-clash.yaml`
- **QX 用不了**（不支持 VLESS）
