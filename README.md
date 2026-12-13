# Free Games · 免费游戏

## 中文

菜单栏免费游戏：Epic 每周免费、Steam 限免、GOG 赠送游戏一处看全，带原价和领取截止时间；24 小时内截止的标红并弹提醒，底部还有 Epic 即将免费预告。每 6 小时自动更新，无需账号和 Key。只提醒不自动领取，点击游戏打开领取页。

**用法**：下载 `free-games.bar` 双击安装，或在 Awesome.Metrix.Bar 里安装。看到想领的点游戏名，登录商店点领取即可。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard for free games you
can keep: Epic weekly freebies, Steam limited-time freebies and GOG
giveaways, with claim deadlines so you never miss one.

![Preview](previews/preview-1.png)

- Menu bar shows `免费游戏 6` — how many games are claimable right now —
  and warns when one ends within 24 hours.
- Panel lists each game with its store (Epic / Steam / GOG), original
  price and claim deadline; games ending within 24 hours are highlighted
  in red. Upcoming Epic freebies are shown at the bottom.
- Click a game to open its claim page in your browser.
- Refreshes every 6 hours. No account, no API key.

## Data sources

- **Epic**: the official Epic Games Store `freeGamesPromotions` feed
  (weekly free games, exact claim windows).
- **Steam / GOG** (and extra Epic giveaways): the free
  [GamerPower API](https://www.gamerpower.com/api-read), deduplicated
  against the Epic feed.

## Notes

- This is a reminder dashboard: it never logs in or claims games for
  you. Claiming happens on the store page.
- Deadlines are shown in your local time; games without a published end
  date show 截止未公布 (deadline not announced).
- Steam entries are usually limited-time "free to keep" offers or key
  giveaways — check the claim page for the exact terms.
- Availability can vary by region; the store page is the final word.

## Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once
listed, or download `free-games.bar` from this repository and open it
with Metrix.Bar.

## License

MIT

---

# Free Games · 免费游戏（中文）

[Metrix.Bar](https://metrix.bar/) 菜单栏免费游戏看板：Epic 每周免费游戏、
Steam 限免、GOG 赠送游戏，带领取截止时间，不再错过白嫖。

- 菜单栏显示 `免费游戏 6`，即当前可领数量；有游戏 24 小时内截止时提醒。
- 面板列出每个游戏的商店（Epic / Steam / GOG）、原价和截止时间，
  24 小时内截止的标红；底部显示 Epic 即将免费的游戏。
- 点击游戏直达领取页。
- 每 6 小时刷新，不用账号不用 Key。

## 数据源

- **Epic**：Epic 商店官方 `freeGamesPromotions` 接口（每周免费、准确时间窗）。
- **Steam / GOG**（及 Epic 额外赠送）：免费的
  [GamerPower API](https://www.gamerpower.com/api-read)，与 Epic 官方数据去重合并。

## 说明

- 这是提醒看板，不会登录或替你领取，领取在商店页面完成。
- 截止时间按本机时区显示；没公布截止的显示「截止未公布」。
- Steam 条目多为限时免费保留或 Key 赠送，具体以领取页为准。
- 可领范围可能因地区而异，以商店页面为准。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，
或下载本仓库的 `free-games.bar` 用 Metrix.Bar 打开。

## 许可

MIT
