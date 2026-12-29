# Meow TV 订阅说明（meow 分支）
本分支给猫窝 Meow TV 使用，包含点播站点和直播源。点播用 `csp_` 站点 + dex 爬虫包，适合电视「本机执行」；直播以国内频道为主，同时保留港澳台、海外及中文频道列表供切换。

## 订阅地址

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json
```

## 配置文件

| 配置 | 说明 |
| --- | --- |
| `meow.json` | Meow TV 点播（43 个站点）+ 直播（12 组）订阅 |
| `jar/spider.jar` | 主爬虫包（dex），多数点播站点共用 |
| `nitan.png`（站点单独引用） | 泥潭爬虫包（dex），供欧乐/爱壹帆/咕噜4K 使用 |

主爬虫包地址：

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/jar/spider.jar;md5;979a0f38641dc90f27fcb0f1209cf025
```

海外站点爬虫包地址：

```text
https://raw.githubusercontent.com/nitan-tv/nitan/main/nitan.png;md5;398a2603a6bea02aad5b5d6aba21074a
```

## 点播站点（43 个）

| # | 名称 | key | 接口 | 备注 |
| --- | --- | --- | --- | --- |
| 1 | 飞宇影院 | `fyyy` | `csp_XBPQ` |  |
| 2 | 热播 • APP | `热播影视` | `csp_AppRJ` |  |
| 3 | 一起 • APP | `一起影视` | `csp_AppYQK` |  |
| 4 | 看么 • APP | `看么` | `csp_KanJuMe` |  |
| 5 | 咕噜 • APP | `咕噜` | `csp_Gulu` |  |
| 6 | 多多 • 4K | `多多` | `csp_PanWebShare` |  |
| 7 | 师兄 • APP | `师兄` | `csp_AppV7` |  |
| 8 | 剧圈 • APP | `剧圈99` | `csp_App99` |  |
| 9 | 半日 • APP | `半日99` | `csp_App99` |  |
| 10 | 天堂 • APP | `天堂` | `csp_AppDrama` |  |
| 11 | 橘汁 • APP | `橘汁` | `csp_AppDrama` |  |
| 12 | 华谊 • APP | `华谊` | `csp_AppDrama` |  |
| 13 | 苹果 • APP | `苹果` | `csp_AppDrama` |  |
| 14 | 蓝鹰 • APP | `蓝鹰` | `csp_AppQi` |  |
| 15 | 蓝鸟 • APP | `蓝鸟` | `csp_AppQi` |  |
| 16 | 看剧 • 影视 | `看剧` | `csp_KanJuAI` |  |
| 17 | 星辰 • 影视 | `星辰影视` | `csp_XingChen` |  |
| 18 | 旺旺 • 影视 | `旺旺影视` | `csp_Wwys` |  |
| 19 | 独播 • 影视 | `独播影视` | `csp_Duboku` |  |
| 20 | 瓜子 • 影视 | `瓜子影视` | `csp_Gz360` |  |
| 21 | 金牌 • 影视 | `金牌影视` | `csp_Jpys` |  |
| 22 | 爱看 • 影视 | `爱看机器人` | `csp_Ikanbot` |  |
| 23 | 1905 • 影视 | `1905` | `csp_Web1905` |  |
| 24 | 玩偶 • 4K | `玩偶` | `csp_Wogg` |  |
| 25 | 快映 • 4K | `快映` | `csp_PanWebShare` |  |
| 26 | 木偶 • 4K | `木偶` | `csp_PanWebShare` |  |
| 27 | 闪电 • 4K | `闪电` | `csp_PanWebShare` |  |
| 28 | 虎斑 • 4K | `虎斑` | `csp_PanWebShare` |  |
| 29 | 花卷 • 4K | `花卷` | `csp_PanWebShareHJ` |  |
| 30 | 立播 • 4K | `立播` | `csp_Libvio` |  |
| 31 | 七味 • 4K | `七味` | `csp_Qiwei` |  |
| 32 | 指南 • 4K | `指南` | `csp_4KZhinan` |  |
| 33 | 茉莉 • 4K | `茉莉` | `csp_HDmoli` |  |
| 34 | 泡沫 • 4K | `泡沫` | `csp_Pomo` |  |
| 35 | 搬运 • 4K | `搬运` | `csp_BanYunDao` |  |
| 36 | 荐片 • 磁力 | `荐片` | `csp_JianPian` |  |
| 37 | 美剧迷 • 磁力 | `美剧迷` | `csp_MeijuMi` |  |
| 38 | 电影港 • 磁力 | `电影港` | `csp_DianYingG` |  |
| 39 | New6V • 磁力 | `New6v` | `csp_New6v` |  |
| 40 | 迅雷吧 • 磁力 | `迅雷吧` | `csp_Xunlei8` |  |
| 41 | 欧乐影院 • 海外 | `oulevod` | `csp_Ol` | 需代理（海外节点） |
| 42 | 爱壹帆 • 海外 | `iyf` | `csp_Iyf` | 需代理（海外节点） |
| 43 | 咕噜4K • 海外 | `gulu4k` | `csp_Gl` | 需代理（海外节点） |

## 直播源（12 组）

| # | 名称 | 地址 |
| --- | --- | --- |
| 1 | 初秋语•ipv4 | <https://gh-proxy.com/https://raw.githubusercontent.com/qist/tvbox/master/list.txt> |
| 2 | 范明明•ipv6 | <https://live.fanmingming.com/tv/m3u/ipv6.m3u> |
| 3 | YueChan•综合 | <https://gh-proxy.com/https://raw.githubusercontent.com/YueChan/Live/main/IPTV.m3u> |
| 4 | Yoursmile•综合 | <https://agit.ai/Yoursmile7/TVBox/raw/branch/master/live.txt> |
| 5 | 精选综合（含海外） | <https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/live.m3u8> |
| 6 | 国内+港澳台+海外 | <https://raw.githubusercontent.com/jamsluuuuu/iptv/main/china-hk-mo-tw-live.m3u> |
| 7 | 央视/卫视/地方 | <https://live.zbds.top/tv/iptv4.m3u> |
| 8 | CCTV专用 | <https://peterhchina.github.io/iptv/CNTV-V4.m3u> |
| 9 | 中文频道 | <https://iptv-org.github.io/iptv/languages/zho.m3u> |
| 10 | 香港澳门 | <https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/channels/hmtv.m3u8> |
| 11 | 台湾 | <https://raw.githubusercontent.com/deshicunxinzhi/iptv-live/main/channels/tw.m3u8> |
| 12 | 国内综合（备用） | <https://epg.pw/test_channels.m3u> |

## 使用方式
1. Meow TV「设置 → 本机执行」启动本机网关。
2. 「搜索与源 → 配置地址」填订阅地址，读取后选「切换（替换）」并确认导入。
3. 直播源如未随配置带入，在「设置 → 直播源 → 从 TVBox / 源包导入直播源」粘贴同一个订阅地址，勾选导入。
4. 点播在首页/搜索使用，直播在独立「直播」入口切换源。

## 本机网络测试记录（Windows + HA 代理）

测试方式：在用户 Windows 本机用同一命令分别直连和显式经 `http://192.168.1.96:7890` 请求，不修改电脑系统代理。

### 点播海外源

| 站点/域名 | 国内直连 | 经 HA 代理 | 结论 |
| --- | --- | --- | --- |
| 欧乐影院（olehdtv.com / olelive.com） | 403 | 200 | 已加入 `meow.json` |
| 爱壹帆（uvod.tv / api-h5.uvod.tv） | 403 | 200 | 已加入 `meow.json` |
| 咕噜4K（glgl.tv） | 超时 | 200 | 已加入 `meow.json` |
| 独播库（dbku.tv） | 200 | 200 | 直连可用，已有独播源故不重复添加 |
| 橘汁（gdsaj.hzhcbkj.cn） | 200 | 200 | 直连可用，已有橘汁源故不重复添加 |
| 在线之家（zxzj.vip） | 超时 | SSL 失败 | 未加入 |
| 鸭奈飞（yanetflix.com） | 超时 | 526 | 未加入 |
| 奈飞中文 / 美剧网 / 4K电影网 / 小宝影院 | 失败或 403 | 403 / 502 / SSL失败 / 403 | 未加入 |

### 直播源

- 当前配置内 8 组直播源：直连与 HA 代理均返回 200。
- 补测旧配置中 16 组直播源，补回以下 4 组可用源（已加入 `meow.json`）：

| 名称 | 直连 | 经 HA 代理 | 结论 |
| --- | --- | --- | --- |
| 初秋语•ipv4 | 200 | 200 | 已加入；代理更快 |
| 范明明•ipv6 | 超时 | 200 | 已加入（需代理） |
| YueChan•综合 | SSL 超时 | 200 | 已加入（需代理） |
| Yoursmile•综合 | 200 | 200 | 已加入 |

> 未加入：YanG•综合/直播/体育（代理断开）、MemoryC•综合（404）、Ray•综合（404）、肥猫•综合（404）、俊于•综合（404/502）；电台、MV、YouTube 非本次主要电视直播需求，暂未重复加入。

## 代理与测试说明
- `meow.json` 的 `proxy` 列表已补充海外站点域名通配（`olelive`、`olehdtv`、`uvod`、`tripdata`、`glgl`、`hkybqufgh`），供支持按 host 代理的客户端使用；Meow 自身的全局代理在「设置 → 网络与加速 → 代理」配置。
- 电视原生播放器默认直连，如需播放流量也走代理，需开启「原生播放器（TV / iOS）也走代理」。
- 代理可以绕开直连线路被限速/封锁的场景，但会消耗代理流量；若瓶颈在代理节点或源站本身，则无法绕开。

## 上游说明
- 点播站点整理自现有 `jsm.json` 的 `csp_` 站点（主爬虫包为仓库内 `jar/spider.jar`）；新增海外站点来自 `nitan-tv/nitan` 配置，站点单独引用其 `nitan.png` 爬虫包。
- 直播列表来自公开聚合源及旧配置补回项：`deshicunxinzhi/iptv-live`、`jamsluuuuu/iptv`、`iptv-org/iptv`、`live.zbds.top`、`peterhchina/iptv`、`epg.pw`、`qist/tvbox`、`fanmingming/live`、`YueChan/Live`、`Yoursmile7/TVBox`。
