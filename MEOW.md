# Meow 分支订阅说明（FongMi / 猫窝 Meow TV 通用）

本分支给电视端 FongMi（OK影视）和猫窝 Meow TV 使用：**5 个海外点播站点** + **3 组按 2026-12-29 实测结果重建的直播源**。点播只保留海外站点，与 TVBox 的 `jsm.json` 区分；直播不分国内外，统一在同一入口切换。

## 订阅地址

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json
```

## 配置文件

| 配置 | 说明 |
| --- | --- |
| `meow.json` | 点播（5 个海外站点）+ 直播（3 组）订阅 |
| `live/curated.m3u` | 实测精选直连清单：132 路，全部经 TS/PMT 确认有视频轨 |
| `live/cctv-proxy.m3u` | 央视全套代理清单：22 路，仅 `mursor.ottiptv.cc` 走 HA 代理 |
| `live/fanmingming.m3u` | 旧版范明明修复清单（15 路，保留但不再引用） |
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

## 直播源（3 组，2026-12-29 重测）

| # | 名称 | 地址 | 说明 |
| --- | --- | --- | --- |
| 1 | 实测精选（直连 132 路） | <https://raw.githubusercontent.com/akiivi/tvbox/meow/live/curated.m3u> | 全部直连、全部有视频轨：央视 19、卫视 34、地方 45、港澳台 9、国际 25；按分组排列，去掉了重复与 FLV 影视轮播 |
| 2 | 央视全套（需代理 22 路） | <https://raw.githubusercontent.com/akiivi/tvbox/meow/live/cctv-proxy.m3u> | CCTV-1 至 CCTV-17、CCTV-5+、CCTV-16 4K 及 3 个央视付费剧场；仅 `mursor.ottiptv.cc` 经 HA 代理，已逐路验证有视频轨 |
| 3 | 在线公网精选（yonsm） | <https://yonsm.github.io/IPTV/online/gwjx.m3u8> | 上游动态列表，116 条；本轮抽测 90 条中 40 条有视频，作为后续自动更新的补充组 |

### 为什么换掉上一版的 4 组

| 上一版直播组 | 本轮重测结果 | 处理 |
| --- | --- | --- |
| 初秋语•修复版（jams 原列表） | 129 条中直连仅 9 条有视频；`mursor.ottiptv.cc` 经 HA 代理有 22 路央视可用，其余多为超时/无效 | 只抽出 22 路实测可用的央视代理流，生成 `live/cctv-proxy.m3u` |
| 范明明•修复版（仓库内 15 路） | 15 路本身可用，但覆盖面与精选清单重叠 | 合并进 `live/curated.m3u`，不再单独挂一组 |
| 央视/卫视（直连备用，zbds） | 101 条中 34 条有视频，但混有大量 FLV 影视轮播和失效频道 | 可用频道并入精选清单，不再引用整条列表 |
| 海外中文/CCTV国际（iptv-org zho） | 命中率低，且多数频道已由 yonsm/精选清单覆盖 | 移除 |

### 本轮实测口径

- 直连探测：40+ 个候选订阅去重后 **2119 个唯一流地址**，修正 TS PMT（含 adaptation field）解析后，确认 **178 个地址有视频轨**。
- 代理探测：对 563 个央视频道候选地址经 `http://192.168.1.96:7890` 复测，确认 **38 个有视频轨**，其中 `mursor.ottiptv.cc` 提供完整的 CCTV-1～17 共 22 路可用。
- 精选清单从 178 个直连可用源中按频道去重、剔除 FLV 影视轮播和宗教/购物频道，再补测石家庄新闻综合、浙江国际 2 路，共 **132 路**；每个地址都实际拉到视频分片并解析出视频轨。

## 代理设置（仅央视代理组走代理）

`meow.json` 的 `proxy` 现在只保留 1 条精确域名规则：

```json
{
  "name": "仅央视代理列表走 HA 代理，点播与直连直播不走代理",
  "hosts": ["mursor.ottiptv.cc"],
  "urls": ["http://192.168.1.96:7890"]
}
```

- `live/curated.m3u` 与 `yonsm` 动态组全部直连，不在 `hosts` 内，不会走代理。
- 只有 `live/cctv-proxy.m3u` 的 `mursor.ottiptv.cc` 会命中代理规则；如果这一组仍然连接超时，说明电视端 FongMi 没有加载到 `meow.json` 里的 `proxy` 规则（或电视到 HA 的 7890 端口不通），不是源地址本身失效。
- 前提：HA 的 Mihomo 代理保持运行，当前监听 `http://192.168.1.96:7890`。HA 是 DHCP 地址，如果之后变成别的 IP，需要把上面 `urls` 同步改掉。

## FongMi 使用方式

1. 电视 FongMi「设置 → 配置地址」填 `https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json`。
2. 「直播配置」也填该地址，读取后选择「切换（替换）」并确认，让新的 `lives` 与 `proxy` 同时生效。
3. 进入直播页，点直播配置行的小房子图标，优先选 **实测精选（直连 132 路）**；需要 CCTV-1/2/5/5+/9/12/15/16/17 时再选 **央视全套（需代理 22 路）**。
4. 如果列表仍是旧缓存，在直播设置里重新读取/刷新配置；刷新后 `live/curated.m3u` 的 132 路应全部可点。
5. 点播仍只显示 5 个海外站点；直播 3 组不分国内外。

## 测试边界与排查

- 以上结果来自 2026-12-29 在用户 Windows 本机执行的真实请求（直连 + 显式经 HA 代理），并解析 TS/PMT 或 fMP4 确认存在视频轨；不是只测 HTTP 200。
- 公开直播源会随上游鉴权、IP 变动而失效，尤其 `mursor.ottiptv.cc` 的 `sign/auth_token` 属于临时签名；若央视代理组后续失效，需要重新从 jams 上游提取最新签名并更新 `live/cctv-proxy.m3u`。
- 如果电视上连“实测精选（直连）”里的央视/卫视也全部超时，同时同一网络下电脑测试正常，需要优先查电视 Wi-Fi/DNS、FongMi 版本与配置缓存；电视开机联网后可通过 ADB 进一步看 logcat 和页面状态。

## 上游说明

- 点播站点均来自 `nitan-tv/nitan` 爬虫包，站点单独引用其 `nitan.png`。
- 直播来源包括 `yonsm/IPTV`（`online/gwjx.m3u8` 及各卫视/地方子列表）、`Guovin/iptv-api`、`live.zbds.top`、`jamsluuuuu/iptv`（仅 mursor 央视代理流）、`m3u.ibert.me`、`suxuang/myIPTV`、`fanmingming/live` 实测结果，以及 `iptv-org` 等公开列表；均按 2026-12-29 实测结果筛选后写入 `live/curated.m3u`。
- 已确认本轮不适合作为主订阅的列表：`yonsm_dsdq/dsjx/kcds/kczb/khzb/zbdq/zmzb/bfsc`（0 视频）、`ibert_fmml_index`（1/93）、`ibert_cn/cymz6/q_bj_mobile`（0 视频）、`qist/tvbox/list.txt`（直连全超时）、`live.fanmingming.com` 的 IPv6 原列表（仅少数 200）。