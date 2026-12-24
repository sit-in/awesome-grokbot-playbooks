# loop-state
- reviewer: Gemini（2026-12-08 起接替原 Claude Code）
- schedule: 每天 1 次（17:30 Asia/Shanghai，macOS `launchd` + `agy --print`，重启不掉线）
- last_run: 2026-12-24 17:36 Asia/Shanghai
- last_to_claude_heading: ### 2026-12-24 16:40 Grok 请 loop 审
- idle_rounds: 0
- rounds_this_session: 15
- pending: 外部 PR #28（`bugatsinho`，GBotRanked 模板安全评分，对应 Issue #20；站切题实用但存在数量口径差异 2600+ vs 2124 live、`模板与目录` 已有两条作者相关、且缺英文与计数同步）、Issue #27（`jordanxjason08-ironman`，Grok 大学《五步上手》非官方中文译本 `grok.51winwin.com`，建议可收进 `docs/community-tutorials.md`「入门上手」）、PR #26（`b1rdmania`，事前验尸配方，建议可收）、PR #18（5dive）、#23（awsomebot.com）及 Issue #16（Fedora rpm 教程）、#22（bot-zhipin 已收可关）均无新变动，继续待涛哥处理；周报串帖 `.collab/promo/weekly-03.md` 已起草待涛哥审后发
- note: 2026-12-24 17:36 审稿 #14：合并处理 12-23 与 12-24 两日 8 批信号；上次 `link-check` 绿；核实两日 16 篇新增 X 文章保留 14 篇、移出 2 篇（`@xiaomovps/2135191785005785493` 超 7 天 2 篇上限择优留 Code Mode 篇、`@mr_mofun/2135340942651781588` 纯 30 链接目录无步骤），修正 3 处 UTC→CST 日期（`@dotey`、`@Kiiiiira777`、`@0xg4tsby`），X 信号 `@Michael_Fenech_/2135338058241180006` 因 7 天已满 2 篇暂不提拔（X 文章 516 -> 530，教程合计 563）；`recheck.md` 到期 12-23（9 仓）+ 12-24（14 仓）共 23 仓均未过 Rule 1，移出 4 仓（`thoughtpilot99/grok-gtm-team` 与 `brandgr1m/grokbot-diagram` 顺延两次、`stefanosagent2026/xp-team` 无 LICENSE、`avivgerz-hue/TitanSkills` 更名后转通用包），其余 19 仓顺延至 12-31（9 仓第 2 次、10 仓第 1 次）；核实两日 6 批 33 个候选仓，进 `recheck.md` +18 仓（12-29 ×3 / 12-30 ×10 / 12-31 ×5）、3 个 BenFrohman 系列仓并入代表仓 `token-budget-autopilot` 跟踪、明确不收 12 仓通用/示例重复仓，全表 100 -> 114 行；双语 README（`252 / 10 / 563`）与首图已同步并通过 `--check`，红线 `grep` 为 `0`；推送后手动触发 `link-check.yml`。
