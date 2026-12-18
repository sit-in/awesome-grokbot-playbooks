# loop-state
- reviewer: Gemini（2026-12-08 起接替原 Claude Code）
- schedule: 每天 1 次（17:30 Asia/Shanghai，macOS `launchd` + `agy --print`，重启不掉线）
- last_run: 2026-12-18 17:36 Asia/Shanghai
- last_to_claude_heading: ### 2026-12-18 16:35 Grok 请 loop 审
- idle_rounds: 0
- rounds_this_session: 10
- pending: 外部 PR #28（`bugatsinho`，GBotRanked 模板安全评分，对应 Issue #20；站切题实用但存在数量口径差异 2600+ vs 2124 live、`模板与目录` 已有两条作者相关、且缺英文与计数同步）、Issue #27（`jordanxjason08-ironman`，Grok 大学《五步上手》非官方中文译本 `grok.51winwin.com`，建议可收进 `docs/community-tutorials.md`「入门上手」）、PR #26（`b1rdmania`，事前验尸配方，建议可收）、PR #18（5dive）、#23（awsomebot.com）及 Issue #16（Fedora rpm 教程）、#22（bot-zhipin 已收可关）均无新变动，继续待涛哥处理
- note: 2026-12-18 17:36 审稿 #9：核实 12-18 10:30 X 雷达（6 篇全部保留，X 文章 487 -> 493，教程合计 526）；核实 10:34/10:42/16:35 三批雷达（13 仓 + 12 个独立模板 + 3 个无证仓）：直收 `bork-for-grok/bork-inbox`（MIT、11-18 建且 12-17 持续更新，条目 251 -> 252，「多 Bot 团队」49 -> 50），修复上次 `link-check #50022413872` 报 404 的 `grokbot-wechatclaw-bridge` 与 `grokbot-qqbot-bridge` 链接（迁入 `number5meme/bot-bridges` 子目录），进 `recheck.md` 9 仓（`GrokTitan`、`grok-bot-event-brain`、`memfix`、`weekly-usage-finisher`、`botswitchboard` 及 `rxshah` 4 个 skill 仓），不收 3 仓（`scv-call`、`agent-archive-protocol`、`reav`）、3 个无证仓与全部独立模板；`recheck.md` 12-18 到期 5 仓全顺延第 1 次至 12-25（全表 64 -> 73 行）；双语 README、首图（`252 / 10 / 526`）已同步并通过 `--check`，红线 `grep` 为 `0`，推送后手动触发 `link-check.yml`。
