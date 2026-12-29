# Meow 分支订阅说明（FongMi / 猫窝 Meow TV 通用）

本分支给电视端 FongMi（OK影视）和猫窝 Meow TV 使用：**5 个海外点播站点** + **3 组按 2026-12-29 全量重测结果重建的直播源**。点播只保留海外站点，与 TVBox 的 `jsm.json` 区分；直播不分国内外，统一在同一入口切换。

## 订阅地址

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json
```

## 配置文件

| 配置 | 说明 |
| --- | --- |
| `meow.json` | 点播（5 个海外站点）+ 直播（3 组）订阅 |
| `live/curated.m3u` | 直连精选：145 路，全部直连复验有视频轨 |
| `live/cctv-proxy.m3u` | 需代理线路：48 路，全部经 HA 代理复验有视频轨 |
| `jar/spider.jar` | 主爬虫包（dex） |
| `nitan.png`（站点单独引用） | 泥潭爬虫包（dex），供 5 个海外点播站点使用 |

主爬虫包地址：

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/jar/spider.jar;md5;979a0f38641dc90f27fcb0f1209cf025
```

海外站点爬虫包地址：

```text
https://raw.githubusercontent.com/nitan-tv/nitan/main/nitan.png;md5;398a2603a6bea02aad5b5d6aba21074a
```

## 点播站点（5 个，仅海外）

| # | 名称 | key | 接口 | 访问说明 |
| --- | --- | --- | --- | --- |
| 1 | 欧乐影院 • 海外 | `oulevod` | `csp_Ol` | 点播直连；部分线路需海外网络 |
| 2 | 爱壹帆 • 海外 | `iyf` | `csp_Iyf` | 点播直连；部分线路需海外网络 |
| 3 | 咕噜4K • 海外 | `gulu4k` | `csp_Gl` | 点播直连；部分线路需海外网络 |
| 4 | 爱瓜TV • 海外 | `aigua` | `csp_Ag` | 直连较稳 |
| 5 | 优视频(U视) • 海外 | `uvod` | `csp_Ysp` | 点播直连；部分线路需海外网络 |

> 点播域名不写入本分支的直播代理规则，4K 点播不占用 HA 代理流量。已移除原 40 个国内/综合站点，这些内容留在 TVBox 的 `jsm.json` 中，不在本分支重复出现。

## 直播源（3 组，2026-12-29 全量重测）

| # | 名称 | 地址 | 说明 |
| --- | --- | --- | --- |
| 1 | 实测精选（直连 145 路） | <https://raw.githubusercontent.com/akiivi/tvbox/meow/live/curated.m3u> | 央视 21、卫视 30、港澳台 14、地方 62、国际 18；全部直连实测有视频轨 |
| 2 | 完整备用（代理 48 路） | <https://raw.githubusercontent.com/akiivi/tvbox/meow/live/cctv-proxy.m3u> | 央视 22、卫视 8、港澳台 16、地方 2；全部经 HA 代理实测有视频轨 |
| 3 | 在线公网精选（yonsm） | <https://yonsm.github.io/IPTV/online/gwjx.m3u8> | 上游动态列表，作为后续自动更新的补充组 |

### 这一轮是怎么重测的

不再只整理上一版的三组列表，而是把之前找过的全部候选重新过了一遍：

- 汇总历次收集的直播候选（初秋语原始列表、范明明修复版、初秋语修复版 jams、qist 多份列表、zbds、cctv、zho、tw、yonsm、Guovin、ibert、suxuang 等）并按目标频道筛选，去重后对本机网络逐一测试 **4039 个唯一地址**：直连失败再走 `http://192.168.1.96:7890` 代理测，实际拉流并解析 TS/PMT（或 fMP4）确认存在视频轨。
- 关键旧源结果：初秋语原始 China Mobile 列表 202 条 **0 条可播**（直连/代理均超时）；范明明修复版 81 条 **12 条可播**；初秋语修复版 jams 401 条 **161 条有视频轨**（27 直连、134 需代理）；qist 多份列表合计 100+ 条可用；上一版精选 132 条中 128 条仍可播。
- 再从所有可播地址里按频道名去重、优先当前已验证线路和官方源，挑出 **直连 145 路**、**代理 48 路**，写入两份 m3u 后又逐条复验，最终 193 路全部通过；复验失败的已去掉（例如 `台视` hrtv 超时已从直连移除）。
- 代理组不再只有央视：把 jams/港台列表里经代理可播的港澳台、卫视、地方台也收进来了（港澳台 16 路、卫视 8 路、地方 2 路）。

## 代理设置（仅代理列表走代理）

`meow.json` 的 `proxy` 只匹配这 9 个直播域名，点播和直连直播都不走代理：

```json
{
  "name": "仅代理直播列表走 HA 代理，点播与直连直播不走代理",
  "hosts": [
    "4gtv.cnlive.club",
    "50.7.38.210",
    "d2jc41c1shgcol.cloudfront.net",
    "h5cdn3.kylintv.tv",
    "h5cul1yar48um3t.wcetv.com",
    "live.264788.xyz",
    "mursor.ottiptv.cc",
    "php.jdshipin.com",
    "restream.pdtvhd.com"
  ],
  "urls": ["http://192.168.1.96:7890"]
}
```

- 直连清单 `live/curated.m3u` 使用的主机与上面 9 个域名无重叠，不会被路由到代理。
- 前提：HA 的 Mihomo 代理保持运行，当前监听 `http://192.168.1.96:7890`。HA 是 DHCP 地址，如果之后变成别的 IP，需要把上面 `urls` 同步改掉。
- 代理清单里含签名/临时 token 的流（如 `mursor.ottiptv.cc`、`4gtv`、`live.264788.xyz`）可能随上游失效，失效后需重新抓最新地址替换。

## FongMi 使用方式

1. 电视 FongMi「设置 → 配置地址」填 `https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json`。
2. 「直播配置」也填该地址，读取后选择「切换（替换）」并确认，让新的 `lives` 与 `proxy` 同时生效。
3. 进入直播页，点直播配置行的小房子图标，优先选 **实测精选（直连 145 路）**；缺少的央视/卫视/港澳台频道再选 **完整备用（代理 48 路）**。
4. 如果列表仍是旧缓存，在直播设置里重新读取/刷新配置。
5. 点播仍只显示 5 个海外站点；直播 3 组不分国内外。

## 测试边界与排查

- 以上结果来自 2026-12-29 在用户 Windows 本机执行的真实请求（直连 + 显式经 HA 代理），并解析 TS/PMT 或 fMP4 确认存在视频轨；不是只测 HTTP 200。
- 公开直播源会随上游鉴权、IP 变动而失效，尤其 `mursor.ottiptv.cc` 的 `sign/auth_token` 属于临时签名；若后续失效，需要重新从上游提取最新签名并更新 `live/cctv-proxy.m3u`。
- 如果电视上连“实测精选（直连）”也大量超时，同时同一网络下电脑测试正常，优先查电视 Wi-Fi/DNS、FongMi 版本与配置缓存；电视开机联网后可通过 ADB 查看 logcat。

## 上游说明

- 点播站点均来自 `nitan-tv/nitan` 爬虫包，站点单独引用其 `nitan.png`。
- 直播来源包括 `yonsm/IPTV`、`live.zbds.top`、`jamsluuuuu/iptv`、`qist/tvbox` 多份列表、`fanmingming/live`、`Guovin/iptv-api`、`m3u.ibert.me`、`suxuang/myIPTV`、`iptv-org` 等公开列表；均按 2026-12-29 实测结果筛选后写入。
