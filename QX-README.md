# Quantumult X（圈X）也能用 —— 更正 + 原生配置

**更正**：之前说「圈X 用不了」是**错的**（照抄了压缩包里过期的 README）。
Quantumult X **v1.5.5 起已支持 VLESS：TLS / REALITY / XTLS-Vision**；**v1.6.0 起支持 AnyTLS**。
所以 CNIX 那批 100% `VLESS+TLS+REALITY+xtls-rprx-vision` 的节点，**圈X 直接能用**，前提是圈X 升到 1.5.5+。

## 交付（QX 原生格式，不是 clash）

| 文件 | 内容 | 链接 |
|---|---|---|
| `qx-cnix.conf` | CNIX 201 活节点（完整配置，含 general/dns/policy/filter_local） | `https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-cnix.conf` |
| `qx-cnix-servers.txt` | 只含 `[server_local]` 段，贴进现有配置 | `https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-cnix-servers.txt` |
| `qx-longexp.conf` | 长到期 361 活节点（118 SS + 3 Trojan + 240 VLESS） | `https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-longexp.conf` |
| `qx-longexp-servers.txt` | 同上，只含 `[server_local]` | `https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-longexp-servers.txt` |

## QX 的 VLESS/REALITY 语法（本包用的就是这套，取自 QX 官方 sample.conf）

```
vless=<host>:<port>, method=none, password=<uuid>, obfs=over-tls, obfs-host=<sni>, \
reality-base64-pubkey=<public-key>, reality-hex-shortid=<short-id>, \
vless-flow=xtls-rprx-vision, tls-verification=false, fast-open=false, udp-relay=true, tag=<名字>
```

要点：
- `method=none`（VLESS 无加密）
- `obfs=over-tls` 是「套 TLS」，**不是** ss 的 `obfs=tls` 混淆
- 出现 `reality-base64-pubkey` 时，标准 TLS 自动换成 **REALITY**，此时用 iOS 26 Safari 指纹握手
- `reality-hex-shortid` 必须是**十六进制**（本包 4 位或 8 位）
- `vless-flow=xtls-rprx-vision` 开 Vision
- **tag 里不能有逗号**（本包已把逗号替换掉）

## 域名版要注意的 DNS

CNIX 域名版节点用的是面板私有域名（`.stl/.ttl/.lit/.link/.lol`），要在 QX 里解析得走私有 DNS：

```
[dns]
no-ipv6
server = 8.211.179.140
server = 223.5.5.5
```

本包的 `qx-*.conf` 已经把这段写进去了。若把 `[server_local]` 片段贴进自己的配置，**记得自己也加上上面这行 `server = 8.211.179.140`**，否则私有域名解析不到。

## 圈X 仍然不支持的

- **Hysteria2 / TUIC**：QX 至今不支持（本包已自动跳过这些节点）
- （SS2022 现在支持了；VLESS/REALITY/XTLS-Vision 1.5.5+ 支持；AnyTLS 1.6.0+ 支持）

## 导入方式（三种，挑一种）

### 方式 A：当「节点订阅」自动更新（推荐）
在 圈X → 节点 → 添加订阅，或在自己的 conf 里加：

```
[server_remote]
https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-cnix-sub.txt, tag=CNIX, update-interval=-1
```

URL（纯节点行，无段头，QX 的 server_remote 资源格式）：
- CNIX 201 活节点：`https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-cnix-sub.txt`
- 长到期 361 活节点：`https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-longexp-sub.txt`

### 方式 B：当「远程配置文件」整份托管
圈X → 配置文件 → 远程配置，填：
- `https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-cnix.conf`
- `https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-longexp.conf`

### 方式 C：手动贴
把 `qx-cnix-servers.txt` 的 `[server_local]` 段贴进现有配置的 `[server_local]`，再在 `[policy]` 里加上分组引用。

> 国内手机拉 raw.githubusercontent.com 若卡，用镜像前缀替换：
> `https://ghproxy.net/https://raw.githubusercontent.com/xiawenze/spec1220/main/qx-cnix-sub.txt`
> 或 `https://cdn.jsdelivr.net/gh/xiawenze/spec1220@main/qx-cnix-sub.txt`

3. 导入前**先关掉手机上的 VPN/代理**，否则拉订阅/连通性检测会走它自己。

生成 2026-12-22 · 节点为 mihomo v1.19.2 真测存活者
