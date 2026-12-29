# Meow 分支订阅说明（FongMi / 猫窝 Meow TV 通用）

本分支给电视端 FongMi（OK影视）和猫窝 Meow TV 使用，包含 **5 个海外点播站点**和 **4 组实测可用的直播源**。点播只保留海外站点，与 TVBox 的 `jsm.json` 区分；直播不分国内外，统一在同一入口切换。

## 订阅地址

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json
```

## 配置文件

| 配置 | 说明 |
| --- | --- |
| `meow.json` | 点播（5 个海外站点）+ 直播（4 组实测可用源）订阅 |
| `live/fanmingming.m3u` | 范明明•修复版直播清单（仅保留实测有视频轨的直连频道） |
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
| 1 | 欧乐影院 • 海外 | `oulevod` | `csp_Ol` | 需经 HA 代理（站点 `olehdtv.com` 直连 403） |
| 2 | 爱壹帆 • 海外 | `iyf` | `csp_Iyf` | 需经 HA 代理（接口 `api.tripdata.app` 直连 403） |
| 3 | 咕噜4K • 海外 | `gulu4k` | `csp_Gl` | 需经 HA 代理（`glgl.tv` 直连超时） |
| 4 | 爱瓜TV • 海外 | `aigua` | `csp_Ag` | 直连/代理均可达 |
| 5 | 优视频(U视) • 海外 | `uvod` | `csp_Ysp` | 需经 HA 代理（`www.uvod.tv` / `api-h5.uvod.tv` 直连 403） |

> 已从 Meow 点播中移除原 40 个国内/综合站点，这些内容留在 TVBox 的 `jsm.json` 中，不在本分支重复出现。

## 直播源（4 组，2026-12-29 实测）

| # | 名称 | 地址 | 说明 |
| --- | --- | --- | --- |
| 1 | 初秋语•修复版 | <https://raw.githubusercontent.com/jamsluuuuu/iptv/main/china-hk-mo-tw-live.m3u> | 央视/卫视主用；48 路央视/卫视视频流经 HA 代理实测可用，含港澳台/海外分组 |
| 2 | 范明明•修复版 | <https://raw.githubusercontent.com/akiivi/tvbox/meow/live/fanmingming.m3u> | 15 路直连频道：CGTN 4 路 + 卫视 10 路 + 浙江国际，全部有视频轨 |
| 3 | 央视/卫视（直连备用） | <https://live.zbds.top/tv/iptv4.m3u> | 10 路直连视频流（CGTN、东南/湖南/黑龙江/内蒙古卫视等） |
| 4 | 海外中文/CCTV国际 | <https://iptv-org.github.io/iptv/languages/zho.m3u> | 实测 3 路有视频轨（CCTV-4 America、CCTV-13 HD、CGTN Global Biz） |

### 原 12 组为什么缩减为 4 组

2026-12-29 对原列表逐一重测后，原 `初秋语•ipv4`、`范明明•ipv6` 等上游本身已大面积失效：

| 原直播组 | 重测结果 | 处理 |
| --- | --- | --- |
| 初秋语•ipv4（`qist/tvbox/list.txt`） | 202 条全部直连超时，经代理 502 | 替换为 `初秋语•修复版`（jams 可用央视/卫视源） |
| 范明明•ipv6（`live.fanmingming.com/.../ipv6.m3u`） | 82 条中 49 条 403、19 条 400，仅 14 条 200（浙江频道/CGTN） | 替换为 `范明明•修复版`（15 路直连视频） |
| YueChan•综合 | 全部为 `rtp://` 组播地址，电视端不可用 | 移除 |
| Yoursmile•综合 | 域名已停放，返回跳转 HTML | 移除 |
| 精选综合（含海外） | 标为 CCTV 的线路实际是 AAC 音频流（无视频轨） | 移除 |
| 国内+港澳台+海外（jams 原列表） | 已作为“初秋语•修复版”来源 | 合并 |
| 央视/卫视/地方（zbds） | 10 路视频直连可用 | 保留为直连备用 |
| CCTV专用（CNTV-V4） | 仅 9 路视频，且与范明明修复版重复 | 合并 |
| 中文频道（iptv-org zho） | 3 路视频可用 | 保留为海外中文/CCTV国际 |
| 香港澳门（hmtv） | 拉取失败 | 移除 |
| 台湾（tw.m3u8） | 仅 1 条且视频轨检测失败 | 移除 |
| 国内综合（备用，epg.pw） | 全部不可用 | 移除 |

## 代理设置（仅直播走代理，点播直连）

`meow.json` 的 `proxy` 为 FongMi 兼容的按域名规则：

```json
{
  "name": "直播线路（仅直播域名走 HA 代理，点播直连）",
  "hosts": ["mursor.ottiptv.cc", "go.bkpcp.top", "..."],
  "urls": ["http://192.168.1.96:7890"]
}
```

- 本次新增直播域名：`mursor.ottiptv.cc`（初秋语修复版央视/卫视主线路，直连 8 秒超时，经 HA 代理 302/200）、`go.bkpcp.top`（CCTV-13 HD 等备用线路）。
- 规则共 21 个直播域名，点播域名不在规则内，保持直连，不会让 4K 点播消耗代理流量。
- 前提：HA 的 Mihomo 代理保持运行（当前监听 `http://192.168.1.96:7890`，`PROXY` 为 `AUTO`）。

## FongMi 使用方式

1. 电视 FongMi「设置 → 配置地址」填 `https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json`。
2. 「直播」配置同样填该地址，读取后选择「切换（替换）」并确认。
3. 进入直播页，点直播配置行的小房子图标选择直播源：`初秋语•修复版` 或 `范明明•修复版`。
4. 若列表是旧缓存，在直播设置里重新读取/刷新配置；新配置生效后，`初秋语•修复版` 的央视/卫视会通过 `mursor.ottiptv.cc` 走 HA 代理。
5. 点播仍只显示 5 个海外站点；直播 4 组不分国内外。

## 测试边界

以上为 2026-12-29 在用户 Windows 本机和 TV FongMi 网络环境下的实测结果（直连 + 显式经 HA 代理），并解析 TS/PMT 确认存在视频轨。直播源属于公开共享资源，上游随时可能调整或鉴权；如个别频道失效，优先切换同组的备用频道或其他直播组。

## 上游说明

- 点播站点均来自 `nitan-tv/nitan` 爬虫包，站点单独引用其 `nitan.png`。
- 直播列表来自 `jamsluuuuu/iptv`、`live.zbds.top`、`iptv-org/iptv`，以及从 `fanmingming/live` 实测后重建的 `live/fanmingming.m3u`；失效的 `qist/tvbox/list.txt`、`YueChan/Live`、`Yoursmile7/TVBox`、`epg.pw`、`deshicunxinzhi/iptv-live` 等已不再引用。