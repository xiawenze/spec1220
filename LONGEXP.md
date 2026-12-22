# 长到期订阅清单（按「到期时间」从晚到早）

- 生成 2026-12-22 · 出口走代理 · 真测 mihomo v1.19.2 `GET /proxies/{name}/delay` (gstatic 204, 5s)
- 表里 `活/总` = 真测通过 / 订阅里可测节点数

| 到期 | 活/总 | 最快 | 名称 |
|---|---|---|---|
| 2100-01-01 | 0/7 | — | Digilink(45.76.97.27) |
| 2099-12-31 | 20/20 | 335ms | 悠然网络/180222 |
| 2099-11-12 | 19/20 | 195ms | 悠然网络/180222 |
| 2099-10-29 | 20/20 | 190ms | 悠然网络/180222 |
| 2099-10-28 | 19/20 | 198ms | 悠然网络/180222 |
| 2099-10-26 | 20/20 | 179ms | 悠然网络/180222 |
| 2099-03-10 | 20/20 | 186ms | 悠然网络/180222 |
| 2038-01-01 | 6/8 | 402ms | Korea StillFit |
| 2035-01-01 | 2/3 | 1632ms | sslip.io(vless888) |
| 2033-05-18 | 0/35 | — | 无束云 129.146.47.212 |
| 2030-01-01 | 6/6 | 520ms | 极客云 218.244.155.18:8090 |
| 2030-01-01 | 1/2 | 769ms | Nexus 198.200.58.232:3389 |
| 2030-01-01 | 27/78 | 443ms | 源星雾 |
| 2027-12-16 | 18/18 | 369ms | 极连云/光速云 sublink02 |
| 2027-12-03 | 2/12 | 596ms | 内部使用 43.239.249.153 |
| 2027-11-16 | 59/60 | 405ms | FlyV |
| 2027-11-05 | 51/58 | 357ms | 光速云 api1 |
| 2027-10-10 | 52/57 | 425ms | U1S1 |
| 2027-01-23 | 0/0 | — | IPLC.APP mysub.cc |
| 2027-01-14 | 19/20 | 507ms | 飞猫云 |

## 原始订阅链接（复制即用）

```
# 2100-01-01  Digilink(45.76.97.27)  (0/7 活)
http://45.76.97.27/api/v1/client/subscribe?token=35dbff0bcb357946c625a430e38ecc82
# 2099-12-31  悠然网络/180222  (20/20 活)
http://43.163.217.175:81/api/v1/client/subscribe?token=fb60c042796271e7437bde3a82c3f513&flag=clash
# 2099-11-12  悠然网络/180222  (19/20 活)
http://43.163.217.175:81/api/v1/client/subscribe?token=35b4d21358fb7761cf0041c83891cb19&flag=clash
# 2099-10-29  悠然网络/180222  (20/20 活)
http://43.163.217.175:81/api/v1/client/subscribe?token=59bc0ad420154940cec8d63e70382b01&flag=clash
# 2099-10-28  悠然网络/180222  (19/20 活)
http://43.163.217.175:81/api/v1/client/subscribe?token=3c5bddcaf92441608cfd6f32b9110554&flag=clash
# 2099-10-26  悠然网络/180222  (20/20 活)
http://43.163.217.175:81/api/v1/client/subscribe?token=7dc518397caad76d5145462e996bd8b0&flag=clash
# 2099-03-10  悠然网络/180222  (20/20 活)
http://43.163.217.175:81/api/v1/client/subscribe?token=53b23f8d20c96e3f99f1ec0fdb3e20f6&flag=clash
# 2038-01-01  Korea StillFit  (6/8 活)
https://korea-sub.still-fit.top/sub/korea-vip.yaml
# 2035-01-01  sslip.io(vless888)  (2/3 活)
https://192-3-185-7.sslip.io/s/vless888?format=clash
# 2033-05-18  无束云 129.146.47.212  (0/35 活)
http://129.146.47.212/api/v1/client/subscribe?token=3cbf169391678dc2fc41582a545baa16&flag=clash
# 2030-01-01  极客云 218.244.155.18:8090  (6/6 活)
http://218.244.155.18:8090/clash.yaml
# 2030-01-01  Nexus 198.200.58.232:3389  (1/2 活)
http://198.200.58.232:3389/clash.yaml
# 2030-01-01  源星雾  (27/78 活)
https://sub.yuanxingwumudi.cv/oosaka/e04682539360b82fc6bcaebe01cfa0fe
# 2027-12-16  极连云/光速云 sublink02  (18/18 活)
https://sublink02.gsysubweb.link/api/v1/client/subscribe?token=00fd9f4a6f3a1ae14c354859f59660e5&flag=clashmeta
# 2027-12-03  内部使用 43.239.249.153  (2/12 活)
http://43.239.249.153:5000/api/v1/client/subscribe?token=3bdc5b066fda3aa9e4880114438f08b8&flag=clash
# 2027-11-16  FlyV  (59/60 活)
https://api-one.fvsupapi.xyz/api/v1/client/subscribe?token=2735a48fe81fd01d18ab338a5480b80a&flag=clashmeta
# 2027-11-05  光速云 api1  (51/58 活)
https://api1.lightspeed.lat/api/v1/client/subscribe?token=7440a32d46aec33c68647e8c7e0cc324&flag=clashmeta
# 2027-10-10  U1S1  (52/57 活)
http://8.216.63.65:8000/api/v1/client/subscribe?token=000026253830239f36177c47b2cd11ed&flag=clashmeta
# 2027-01-23  IPLC.APP mysub.cc  (0/0 活)
https://mysub.cc/subscribe/36482/BUY8XBlo8G/all/
# 2027-01-14  飞猫云  (19/20 活)
https://sublink01.flycatyun.cc/api/v1/client/subscribe?token=14000bcea46be8501e2825034ed15408&flag=clashmeta
```

## 说明
- **悠然网络 / 180222**（43.163.217.175:81）到期 2099、20/20 全活、180ms 上下 —— 这批里最耐用的。
- **Digilink(45.76.97.27, 到期2100) 与 无束云(129.146.47.212, 到期2033)** 0 活，理论最长但已死。
- **IPLC.APP / mysub.cc**（143 节点）全部是 `anytls` 协议，mihomo v1.19.2 不支持，本轮未测。
- 免费公益（freekeys / freevpnkeys / freesocks）到期写 2036~2050 是假值，已按铁律剔除。
- CNIX 6 家面板：sublink02 2027-12-16(18/18)、api1.lightspeed.lat 2027-11-05(51/58)、FlyV 2027-11-16(59/60)、U1S1 2027-10-10(52/57)、飞猫云 2027-01-14(19/20)。
