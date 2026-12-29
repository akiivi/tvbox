# Meow TV 订阅说明（meow 分支）
本分支给猫窝 Meow TV 使用，包含海外点播站点和直播源。**点播只保留海外站点**，不再混入 TVBox 主配置（`jsm.json`）里已有的国内/综合站点，方便两个软件分开搜片；**直播不区分国内外**，12 组列表全部保留，国内、港澳台、海外频道都在同一入口切换。

## 订阅地址

```text
https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json
```

## 配置文件

| 配置 | 说明 |
| --- | --- |
| `meow.json` | Meow TV 点播（5 个海外站点）+ 直播（12 组）订阅 |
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
| 4 | 爱瓜TV • 海外 | `aigua` | `csp_Ag` | 直连/代理均可达；配置已加代理兜底 |
| 5 | 优视频(U视) • 海外 | `uvod` | `csp_Ysp` | 需经 HA 代理（`www.uvod.tv` / `api-h5.uvod.tv` 直连 403） |

> 已从 Meow 点播中移除原 40 个国内/综合站点（飞宇、热播、一起、看么、咕噜 APP、独播、瓜子、金牌、1905、磁力类等）。这些内容留在 TVBox 的 `jsm.json` 中，不在 Meow 重复出现。直播仍保持 12 组，未做国内外区分。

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
4. 点播只会在 5 个海外站点中搜索；直播在独立「直播」入口切换 12 组源。
5. 电脑/电视的系统代理或 Meow 内置全局代理保持开启，否则爱壹帆/优视频/咕噜4K 等直连会 403 或超时。

## 本机网络测试记录（Windows + HA 代理）

测试方式：在用户 Windows 本机用同一命令分别直连和显式经 `http://192.168.1.96:7890` 请求，不修改电脑系统代理。以下均为 2026-12-29 复测结果。

### 点播海外源（已加入 Meow）

| 站点/域名 | 国内直连 | 经 HA 代理 | 结论 |
| --- | --- | --- | --- |
| 欧乐影院（`www.olehdtv.com`） | 403 | 200 | 已加入 `meow.json`（`csp_Ol`） |
| 爱壹帆（`api.tripdata.app` 真实接口 `List/GetFilterTagsData`） | 403 | 200 | 已加入 `meow.json`（`csp_Iyf`） |
| 咕噜4K（`glgl.tv`） | 超时 | 200 | 已加入 `meow.json`（`csp_Gl`） |
| 爱瓜TV（`aigua8.com`；接口 `tvapi211.magicetech.com`） | 200 | 200 | 已加入 `meow.json`（`csp_Ag`） |
| 优视频/U视（`www.uvod.tv`；接口 `api-h5.uvod.tv`） | 403 | 200 | 已加入 `meow.json`（`csp_Ysp`，与爱壹帆不是同一接口） |

### 点播候选源（未加入）

| 站点/域名 | 国内直连 | 经 HA 代理 | 结论 |
| --- | --- | --- | --- |
| 独播库（`www.dbku.tv`） | 200 | 200 | TVBox `jsm.json` 已有独播影视，按“两个软件区分”不加入 |
| 瓜子影视（`gz360.tv`） | 200 | 200 | TVBox 已有瓜子影视，不重复加入 |
| 金牌影院（`www.hkybqufgh.com`） | 超时 | 200 | 页面可开，但 TVBox 已有金牌影视，本次不重复加入 |
| 小宝影院（`xiaobaovod.com`） | 200（页面可取） | 200（页面可取） | 首页和搜索 suggest 可达，但 Meow 暂无现成 csp 规则直接接；本轮未加入 |
| 在线之家（`www.xzxj.site`） | 超时（首次偶发 200） | 200 但跳转停放页 `router.parklogic.com` | 域名已停放/失效，不加入 |
| 鸭奈飞 CMS（`newtv.yanaifei.cn`） | 域名解析失败 | 502 | 不加入 |
| 鸭奈飞备用（`netflix.mom`） | 域名解析失败 | SSL EOF | 不加入 |
| 奈飞中文（`www.naifei.org`） | 超时 | 403 | 不加入 |
| 奈飞云 CMS（`45.125.46.41:4433`） | 拒绝连接 | 502 | 不加入 |

### 直播源

- 当前配置内 12 组直播源：此前已逐一实测直连/HA 代理，返回 200。
- 在旧配置 16 组直播源中补回以下 4 组可用源（均已加入 `meow.json`）：

| 名称 | 直连 | 经 HA 代理 | 结论 |
| --- | --- | --- | --- |
| 初秋语•ipv4 | 200 | 200 | 已加入；代理更快 |
| 范明明•ipv6 | 超时 | 200 | 已加入（需代理） |
| YueChan•综合 | SSL 超时 | 200 | 已加入（需代理） |
| Yoursmile•综合 | 200 | 200 | 已加入 |

> 未加入：YanG•综合/直播/体育（代理断开）、MemoryC•综合（404）、Ray•综合（404）、肥猫•综合（404）、俊于•综合（404/502）；电台、MV、YouTube 非本次主要电视直播需求，暂未重复加入。

## 代理与测试说明
- `meow.json` 的 `proxy` 已改为 FongMi 兼容的按域名规则（`hosts` + `urls`）：实测 372 个直播线路域名后，只把直连失败、经 HA 代理可通的 19 个直播域名列进规则，代理地址为 `http://192.168.1.96:7890`；点播域名不在规则内，保持直连。
- 19 个直播域名：`176868.cloud`、`198.204.240.250`、`211.72.174.95`、`69.30.245.50`、`74.91.26.218`、`a-cdn.klowdtv.com`、`cdn.qd.je`、`h5cdn3.kylintv.tv`、`h5cul1yar48um3t.wcetv.com`、`hzbq8pjnoxu7ez0.wcetv.com`、`lihi3.cc`、`live.fanmingming.com`、`live.ntdtv.com`、`live.streamingfast.net`、`live5.tdm.com.mo`、`ottproxy2.ist.ooo`、`php.jdshipin.com`、`sg.jjg.ccwu.cc`、`v3.mediacast.hk`。
- 该规则供 FongMi 等支持配置内按 host 代理的客户端使用；Meow 自身的全局代理在「设置 → 网络与加速 → 代理」配置。
- 电视原生播放器默认直连，如需播放流量也走代理，需开启「原生播放器（TV / iOS）也走代理」。
- 代理可以绕开直连线路被限速/封锁的场景，但会消耗代理流量；若瓶颈在代理节点或源站本身，则无法绕开。

## 测试边界
- 以上为电脑端真实网络请求（直连 + HA 代理）结果，不等同于已在电视端 Meow TV 内逐部播放；新加入的爱瓜TV、优视频如果电视端搜到但播放失败，可在 Meow 里切回爱壹帆/欧乐/咕噜4K，或反馈具体片名再按爬虫源排查。

## 上游说明
- 点播站点均来自 `nitan-tv/nitan` 爬虫包，站点单独引用其 `nitan.png`；本分支不再合并 `jsm.json` 的国内 `csp_` 站点。
- 直播列表来自公开聚合源及旧配置补回项：`deshicunxinzhi/iptv-live`、`jamsluuuuu/iptv`、`iptv-org/iptv`、`live.zbds.top`、`peterhchina/iptv`、`epg.pw`、`qist/tvbox`、`fanmingming/live`、`YueChan/Live`、`Yoursmile7/TVBox`。
