# Free Games · 免费游戏

[Metrix.Bar](https://metrix.bar/) 菜单栏免费游戏看板：Epic、Steam、GOG、itch.io、微软商店、
IndieGala 等多平台限免游戏一处看全，带原价和领取截止时间，不再错过白嫖。
只提醒不自动领取，点击游戏打开领取页。

| 浅色 | 深色 |
| --- | --- |
| ![浅色预览](previews/preview-light.png) | ![深色预览](previews/preview-dark.png) |

- 菜单栏显示 `免费游戏 5`，即当前可领数量；有游戏 24 小时内截止时
  菜单栏给出提醒，悬停看详情。
- 面板按截止时间从近到远列出每个游戏：商店（Epic / Steam / GOG / itch.io / 微软商店 / IndieGala 等）、
  原价、截止时间（本机时区）、剩余时长；24 小时内截止的圆点和
  剩余时间标红。底部显示 Epic 即将免费的游戏预告。
- 点击游戏直达领取页，在商店登录点领取即可。
- 刷新间隔可选（手动 / 1 / 6 / 12 / 24 小时，默认 6 小时），不用账号不用 Key。

**v1.0.6**：数据源扩到多平台——GamerPower 一次拉全部 PC 平台，新增 itch.io、微软商店、IndieGala、Stove、DRM-Free 等（此前只 Steam/GOG/Epic 补充）；列表标商店，纯手机/VR 条目不收，去重与过期过滤不变。

**v1.0.5**：窗口模式声明补齐（置顶/关闭按钮）；点击游戏跳领取页修复（补 shell 权限声明）。

**v1.0.4**：新图标（紫底白手柄圆角方形）；刷新按钮加大；刷新间隔可选（手动 / 1 / 6 / 12 / 24 小时，默认 6 小时，记住选择）。

**v1.0.3**：数据源并行拉取；已截止的游戏和已开始的「即将免费」不再显示/计数；列表可滚动；面板改 solid 材质。

## 设置说明

**配置项**：刷新间隔可选——手动 / 1 / 6 / 12 / 24 小时（默认 6 小时，
面板顶部切换并记住选择），其余无配置项，装上即用。提醒规则固定：
24 小时内截止标红并在菜单栏提醒；没公布截止时间的显示「截止未公布」。
上次拉取的列表缓存在看板本地存储，某个数据源失败时保留旧数据并在
面板底部提示，不会变空白。

**菜单栏显示规则**：常驻显示「免费游戏 + 当前可领数量」；有游戏
24 小时内截止时附带提醒。右键菜单可「立即刷新」，并显示当前可领数。

**刷新频率**：默认每 6 小时自动刷新（间隔可在面板顶部改）；也可点
面板右上角「刷新」或右键菜单「立即刷新」手动拉取。

**权限**：`.bar` 中仅声明两个网络来源——
`store-site-backend-static.ak.epicgames.com`（Epic 官方接口）和
`www.gamerpower.com`（GamerPower API）。无文件、无系统权限，
不收集任何数据。

## 数据源

- **Epic**：Epic 商店官方 `freeGamesPromotions` 接口（每周免费、
  准确的领取时间窗和即将免费预告）。
- **多平台**（Steam / GOG / itch.io / 微软商店 / IndieGala 等）：免费的
  [GamerPower API](https://www.gamerpower.com/api-read) 一次拉全部 PC 平台，与 Epic
  官方数据去重合并；原价以 GamerPower 标注为准。

## 注意事项

- 这是提醒看板，不会登录或替你领取，领取在商店页面完成。
- 截止时间按本机时区显示；没公布截止的显示「截止未公布」。
- Steam 条目多为限时免费保留或 Key 赠送，具体条款以领取页为准。
- 可领范围可能因地区而异，以商店页面为准。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，
或下载本仓库（或 Release）的 `free-games.bar` 双击用 Metrix.Bar 打开。

## 许可

MIT

---

# Free Games (English)

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard for free games you
can keep: giveaways across Epic, Steam, GOG, itch.io, Microsoft Store,
IndieGala and other PC stores
giveaways in one place, with original prices and claim deadlines so you
never miss one. Reminder only — click a game to open its claim page.

| Light | Dark |
| --- | --- |
| ![Light preview](previews/preview-light.png) | ![Dark preview](previews/preview-dark.png) |

- Menu bar shows `免费游戏 5` — how many games are claimable right now —
  and warns when one ends within 24 hours.
- Panel lists games by deadline, soonest first: store (Epic / Steam / GOG / itch.io /
  Microsoft Store / IndieGala and more), original price, deadline in your local time, and time left.
  Games ending within 24 hours get a red dot and red countdown.
  Upcoming Epic freebies are previewed at the bottom.
- Click a game to open its claim page in your browser.
- Adjustable refresh interval (manual / 1 / 6 / 12 / 24 h, default
  6 h). No account, no API key.

## Settings

**Configuration**: the refresh interval is adjustable in the panel —
manual, 1, 6, 12 or 24 hours (default 6 hours, remembered across
restarts); nothing else to configure. The reminder rule is fixed:
games ending within 24 hours are highlighted in red and flagged in the
menu bar; games without a published end date show 截止未公布
(deadline not announced). The last fetched list is cached in local
storage; if a source fails, the old data stays on screen with a note
instead of going blank.

**Menu bar**: always shows "免费游戏" plus the claimable count, with a
warning when a game ends within 24 hours. The right-click menu offers
立即刷新 (refresh now) and the current count.

**Refresh**: every 6 hours by default (adjustable in the panel), or
tap 刷新 in the panel / 立即刷新 in the menu-bar menu.

**v1.0.4**: new colored rounded-square icon (white gamepad on purple),
larger refresh button, selectable refresh interval (manual / 1 / 6 /
12 / 24 h, default 6 h).

**Permissions**: the `.bar` declares network access to exactly two
origins — `store-site-backend-static.ak.epicgames.com` (official Epic
feed) and `www.gamerpower.com` (GamerPower API). No file or system
access, no data collection.

## Data sources

- **Epic**: the official Epic Games Store `freeGamesPromotions` feed
  (weekly free games, exact claim windows, upcoming preview).
- **All other stores** (Steam / GOG / itch.io / Microsoft Store /
  IndieGala …): the free [GamerPower API](https://www.gamerpower.com/api-read)
  in one all-platforms call, deduplicated against the Epic feed;
  original prices come from GamerPower. Mobile-only/VR entries skipped.

## Notes

- This is a reminder dashboard: it never logs in or claims games for
  you. Claiming happens on the store page.
- Deadlines are shown in your local time.
- Steam entries are usually limited-time "free to keep" offers or key
  giveaways — check the claim page for the exact terms.
- Availability can vary by region; the store page is the final word.

## Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once
listed, or download `free-games.bar` from this repository (or its
Releases) and open it with Metrix.Bar.

## License

MIT

- **1.0.5**：补 shell API 声明，点击游戏可打开领取页；面板图标改图片渲染不再黑方块，窗口图标补尺寸

**v1.0.7**：图标改命名图标 ri:gamepad-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest），任务栏图标与置顶关闭对齐。

- **1.0.7** — Named ri:gamepad-line icon and frameless window (hover pin/close, like Speedtest).
