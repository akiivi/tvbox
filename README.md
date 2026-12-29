# TVBox / OK影视 / Meow TV 配置仓库

基于 `qist/tvbox` 维护的个人电视配置仓库，保留原有 TVBox / OK影视配置文件，并新增猫窝 Meow TV 专用订阅分支 `meow`。所有资源均来自各路网友分享，如有侵权，请联系删除。

## FongMi / Meow TV 订阅（`meow` 分支）

- 分支：`meow`
- 订阅地址：`https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json`
- 详细说明与全部点播 / 直播地址：[MEOW.md](https://github.com/akiivi/tvbox/blob/meow/MEOW.md)
- 点播：5 个海外站点（欧乐影院、爱壹帆、咕噜4K、爱瓜TV、优视频/U视），与 TVBox 的 `jsm.json` 明确区分，不再放国内/综合点播站；点播域名不写入直播代理规则，保持直连
- 直播：3 组按 2026-12-29 实测重建的源（不区分国内外，国内频道为主）：
  - `实测精选（直连 132 路）`：<https://raw.githubusercontent.com/akiivi/tvbox/meow/live/curated.m3u>，央视 19 + 卫视 34 + 地方 45 + 港澳台 9 + 国际 25，全部直连且经 TS/PMT 确认有视频轨
  - `央视全套（需代理 22 路）`：<https://raw.githubusercontent.com/akiivi/tvbox/meow/live/cctv-proxy.m3u>，CCTV-1～17、CCTV-5+、CCTV-16 4K 等，仅 `mursor.ottiptv.cc` 走 HA 代理
  - `在线公网精选（yonsm）`：<https://yonsm.github.io/IPTV/online/gwjx.m3u8>，上游动态列表，作为补充
- 直播代理：`meow.json` 仅保留 1 个精确域名 `mursor.ottiptv.cc` → `http://192.168.1.96:7890`；直连精选、yonsm 动态组和 5 个点播站点都不走代理
- 主爬虫包：`https://raw.githubusercontent.com/akiivi/tvbox/meow/jar/spider.jar;md5;979a0f38641dc90f27fcb0f1209cf025`
- 海外站点爬虫包：`https://raw.githubusercontent.com/nitan-tv/nitan/main/nitan.png;md5;398a2603a6bea02aad5b5d6aba21074a`

FongMi 使用方式：在「设置 → 配置地址」和「直播配置」填订阅地址，读取后选择「切换（替换）」并确认导入；直播页点直播配置行的小房子图标，优先选 `实测精选（直连 132 路）`，需要完整央视频道时再选 `央视全套（需代理 22 路）`。Meow TV 使用方式：在「设置 → 本机执行」启动本机网关，在「搜索与源 → 配置地址」填入订阅地址，读取后选择「切换（替换）」并确认导入。

## 仓库配置文件

### `meow` 分支

| 配置 | 说明 |
| --- | --- |
| `meow.json` | FongMi / Meow TV 点播（5 个海外站点）+ 直播（3 组）订阅 |
| `live/curated.m3u` | 实测精选直连清单（132 路，全部有视频轨） |
| `live/cctv-proxy.m3u` | 央视全套代理清单（22 路，仅 mursor 域名走 HA 代理） |
| `live/fanmingming.m3u` | 旧版范明明修复清单（15 路，保留但不再引用） |
| `MEOW.md` | 全部点播站点、直播源地址、本轮实测与失效源替换记录 |
| `jar/spider.jar` | Meow 主爬虫包（dex） |

### `master` 分支

| 配置 | 说明 |
| --- | --- |
| `dianshi.json` | 自用电视配置，点播 + 直播 |
| `jsm.json` | 家庭电视配置，`js.json` + `0826.json` 合集，电视端推荐 |
| `js.json` | drpy(js) 源，含 YouTube 直播 |
| `0821.json` | 大而全配置，含多条点播源、直播线路和解析 |
| `0825.json` | 小而精配置，部分源需要替换成自己的代理地址 |
| `0826.json` | 饭太硬 jar 包和配置 |
| `0827.json` | FongMi 风格 jar 包和配置 |
| `367.json` | 摸鱼儿配置 |
| `0707.json` / `9918.json` / `99188.json` | 其他备用配置 |
| `fty.json` | 饭太硬接口 |
| `XYQ.json` | 香雅情源 |

仓库根目录同时保留了 `list.txt` / `livex.m3u` / `radio.txt` / `zb.txt` 等直播、电台列表，以及 `jar`、`js`、`py`、`lib`、`live`、`json` 等运行资源目录。

订阅示例：

- FongMi / Meow TV：`https://raw.githubusercontent.com/akiivi/tvbox/meow/meow.json`
- TVBox / OK影视：`https://raw.githubusercontent.com/akiivi/tvbox/master/jsm.json`

GitHub 加速前缀可选：`https://github.moeyy.xyz`、`https://mirror.ghproxy.com/`、`https://gh-proxy.com/`、`https://ghproxy.net/`。

## 客户端

1. 猫窝 Meow TV：<https://github.com/upchr/meow>，使用 `meow` 分支订阅。
2. OK影视 / FongMi：<https://github.com/FongMi/Release>，支持直播多线路、自动换源、直播倍速、手机投屏，支持配置内按域名代理。
3. TVBoxOSC：<https://github.com/o0HalfLife0o/TVBoxOSC>，支持直播回放。
4. takagen99：<https://github.com/takagen99/Box>，支持直播回放，界面美观。
5. 皮皮虾：<https://t.me/pipixiawerun>，支持直播回放、弹幕。
6. 手机版 TVBoxOS：<https://github.com/XiaoRanLiu3119/TVBoxOS-Mobile>，竖屏。

## 免责声明

所有以任何方式查看本仓库内容的人、或直接或间接使用本仓库内容的使用者都应仔细阅读此声明。本仓库管理者保留随时更改或补充此免责声明的权利。一旦使用、复制、修改了本仓库内容，则视为您已接受此免责声明。

本仓库管理者不能保证本仓库内容的合法性、准确性、完整性和有效性，请根据情况自行判断。本仓库内容，仅用于测试和学习研究，禁止用于商业用途，不得将其用于违反法律、地区、组织等的法律法规或相关规定的其他用途，禁止任何公众号、自媒体进行任何形式的转载、发布，请不要在中华人民共和国境内使用本仓库内容，否则后果自负。

本仓库内容中涉及的第三方硬件、软件等，与本仓库内容没有任何直接或间接的关系。本仓库内容仅对部署和使用过程进行客观描述，不代表支持使用任何第三方硬件、软件。使用任何第三方硬件、软件，所造成的一切后果由使用的个人或组织承担，与本仓库内容无关。

所有直接或间接使用本仓库内容的个人和组织，应 24 小时内完成学习和研究，并及时删除本仓库内容。如对本仓库内容的功能有需求，应自行开发相关功能。所有基于本仓库内容的源代码，进行的任何修改，为其他个人或组织的自发行为，与本仓库内容没有任何直接或间接的关系，所造成的一切后果亦与本仓库内容和本仓库管理者无关。

## 网盘授权配置

选择《配置 | 中心》进行配置。

特别警告：据传阿里要求使用者不得使用多线程加速方式使用阿里云盘资源，若并发连接数超过 10 有可能导致被限制访问或封禁帐号，所以线程限制设置超过 10 所需承担的风险请使用者自行斟酌。

特别警告 2：迅雷云盘限制极为严格，不要尝试单 token 多用户异地使用，或多线程使用，随时可能封号。

可以透过配置中的“网盘及弹幕配置”视频源快捷获取 32 位 token 及 opentoken。在“网盘及弹幕配置”中扫过任何一个 OpenToken 后，会自动激活“转存原画”功能。

提示：如果遇到极速 GO 原画反复快速报错，不一定是被封号，可尝试杀掉播放器重启，或重启整个播放设备解决。

提示 2：如果遇到视频下载速度被限制在 2M 左右，请尝试在阿里云盘 APP 里退出登录，重新登录，然后删除播放设备 SD 卡的 TV 目录。

## 常见问题

1. 旧版 TVBoxOSC / TVBox / 影视仓提示「md5 缓存失效 / jar err」：这是 TVBoxOSC ≤ 20260914 版本的 ProtectedInitJar 误判（把带 killProcess 的 jar 当作受保护壳，转去 DexNative 加载，而 jar 里没有 DexNative 类），与本仓库 jar 无关，换任何版本的 jar 都一样。升级 TVBoxOSC 到 20261111 或更新的 release 即可正常加载；OK影视 / FongMi 5.x 不受影响。
2. 一定要给 App 存储权限，否则认证信息会丢失、无法写盘。
3. 部分源依赖网络环境，无法访问时请自行配置代理或更换网络；不同客户端对代理的支持不同，部分源只能通过系统代理或 VPN 生效。Meow 分支的海内外站点说明和实测记录见 [MEOW.md](https://github.com/akiivi/tvbox/blob/meow/MEOW.md)。
4. Python 源需要客户端自带 Python 运行时；JS 源需要客户端支持 QuickJS/JS 运行时；Meow 分支的 `meow.json` 只使用 `csp_` + dex 爬虫，不依赖 Python / JS 运行时。

## Star

[![Star History Chart](https://star-history.dera.page/svg?repos=akiivi/tvbox&type=Date)](https://star-history.dera.page/#akiivi/tvbox&Date)