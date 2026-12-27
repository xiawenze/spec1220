# 长到期订阅清单（2026-12-27 复查版 · 按到期从晚到早）

- 上次交付 2026-12-22，本次复查 2026-12-27 · 出口走代理 · mihomo v1.19.2 `GET /proxies/{name}/delay`（gstatic 204，5s）
- `活/总` = 真测通过 / 订阅里可测节点数；`HTTP` = 订阅地址本身的状态码

| 到期 | HTTP | 活/总 | 12-22 时的活/总 | 名称 |
|---|---|---|---|---|
| 2100-01-01 | 200 | **0/7** | 0/7 | Digilink `45.76.97.27` |
| 2099-12-31 | **000** | **死** | 20/20 | 悠然网络/180222 |
| 2099-11-12 | **000** | **死** | 19/20 | 悠然网络/180222 |
| 2099-10-29 | **000** | **死** | 20/20 | 悠然网络/180222 |
| 2099-10-28 | **000** | **死** | 19/20 | 悠然网络/180222 |
| 2099-10-26 | **000** | **死** | 20/20 | 悠然网络/180222 |
| 2099-03-10 | **000** | **死** | 20/20 | 悠然网络/180222 |
| 2038-01-01 | 200 | 10/15 | 6/8 | Korea StillFit |
| 2035-01-01 | 200 | 2/3 | 2/3 | sslip.io(vless888) |
| 2033-05-18 | 200 | **0/35** | 0/35 | 无束云 `129.146.47.212` |
| 2030-01-01 | 200 | **6/6** | 6/6 | 极客云 `218.244.155.18:8090` |
| 2030-01-01 | 200 | 0/2 | 1/2 | Nexus `198.200.58.232:3389` |
| 2030-01-01 | 200 | 9/85 | 27/78 | 源星雾 |
| 2027-12-16 | 200 | 14/18 | 18/18 | 极连云/光速云 sublink02 |
| 2027-12-03 | 200 | 8/12 | 2/12 | 内部使用 `43.239.249.153` |
| 2027-11-16 | 200 | **59/60** | 59/60 | FlyV |
| 2027-11-05 | 200 | 53/60 | 51/58 | 光速云 api1 |
| 2027-10-10 | 200 | 53/57 | 52/57 | U1S1 |
| 2027-01-23 | 200 | 0/143（anytls 未测） | 0/0 | IPLC.APP `mysub.cc`（剩余 2254.8G） |
| 2027-01-14 | 200 | 9/20 | 19/20 | 飞猫云 |

## 5 天里最大的变化

- **❌ 悠然网络 / 180222 `43.163.217.175:81` —— 整批 6 个 token 全部 `000`，主机已经死了。**
  这是上次"最耐用"的那家（2099 到期、20/20 全活、180ms），也是长到期包里占 120 条的主力 → **长到期包因此从 361 条掉到 223 条**。
- ✅ **极客云 `218.244.155.18:8090` 仍 6/6 全活**（2030 到期），是最稳的一条。
- ✅ FlyV / 光速云 / U1S1 都在 50+ 活，稳。
- ⚠️ 源星雾 27→9（总量还涨到 85，是节点变多了但活得少）；Nexus 掉到 0；飞猫云 19→9。
- 仍死的：Digilink（0/7）、无束云（0/35）。
- IPLC.APP `mysub.cc` 仍 200、剩余 2254.8G，但**143 条全是 anytls**，mihomo v1.19.2 测不了（圈X v1.6.0+ 才支持）。

## 原始订阅链接（复制即用）

```
# 2100-01-01  Digilink(45.76.97.27)  (0/7)
http://45.76.97.27/api/v1/client/subscribe?token=35dbff0bcb357946c625a430e38ecc82
# 2099-12-31  悠然网络/180222  (已死 000)
http://43.163.217.175:81/api/v1/client/subscribe?token=fb60c042796271e7437bde3a82c3f513&flag=clash
# 2038-01-01  Korea StillFit  (10/15)
https://korea-sub.still-fit.top/sub/korea-vip.yaml
# 2035-01-01  sslip.io(vless888)  (2/3)
https://192-3-185-7.sslip.io/s/vless888?format=clash
# 2033-05-18  无束云 129.146.47.212  (0/35)
http://129.146.47.212/api/v1/client/subscribe?token=3cbf169391678dc2fc41582a545baa16&flag=clash
# 2030-01-01  极客云 218.244.155.18:8090  (6/6)
http://218.244.155.18:8090/clash.yaml
# 2030-01-01  Nexus 198.200.58.232:3389  (0/2)
http://198.200.58.232:3389/clash.yaml
# 2030-01-01  源星雾  (9/85)
https://sub.yuanxingwumudi.cv/oosaka/e04682539360b82fc6bcaebe01cfa0fe
# 2027-12-03  内部使用 43.239.249.153  (8/12)
http://43.239.249.153:5000/api/v1/client/subscribe?token=3bdc5b066fda3aa9e4880114438f08b8&flag=clash
# 2027-12-16  极连云/光速云 sublink02  (14/18)
https://sublink02.gsysubweb.link/api/v1/client/subscribe?token=00fd9f4a6f3a1ae14c354859f59660e5&flag=clashmeta
# 2027-11-16  FlyV  (59/60)
https://api-one.fvsupapi.xyz/api/v1/client/subscribe?token=2735a48fe81fd01d18ab338a5480b80a&flag=clashmeta
# 2027-11-05  光速云 api1  (53/60)
https://api1.lightspeed.lat/api/v1/client/subscribe?token=7440a32d46aec33c68647e8c7e0cc324&flag=clashmeta
# 2027-10-10  U1S1  (53/57)
http://8.216.63.65:8000/api/v1/client/subscribe?token=000026253830239f36177c47b2cd11ed&flag=clashmeta
# 2027-01-23  IPLC.APP mysub.cc  (anytls 未测)
https://mysub.cc/subscribe/36482/BUY8XBlo8G/all/
# 2027-01-14  飞猫云  (9/20)
https://sublink01.flycatyun.cc/api/v1/client/subscribe?token=14000bcea46be8501e2825034ed15408&flag=clashmeta
```

## 已刷新

`longexp-clash.yaml`（**223 节点**，原 361）· `longexp-base64.txt` · `qx-longexp.conf` / `qx-longexp-servers.txt` / `qx-longexp-sub.txt`（圈X 版同步刷新）
