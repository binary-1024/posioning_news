# 重大事件提醒：The Naughty List——LeaderboardCoup 刚落幕，三伙新攻击团伙圣诞期间再度攻陷 skills.sh 搜索榜首与隐藏热榜

- **披露时间**：2026-12-26（UTC）｜**提醒时间**：2026-12-27 06:15（UTC+8）
- **事件 ID**：`air-naughty-list-skills-sh-three-crews-2026-12`
- **可信度**：高（AIR Research Lab core 级一手追踪报告 + @AaronCTI / URLhaus / BleepingComputer 对关联恶意基础设施独立印证 + 本轮直查 GitHub 证实 4 个核心恶意仓库仍在线）

## 事件概述
2026-12-26，AIR Research Lab 披露 **The Naughty List** 调查报告：在 LeaderboardCoup（约 10,000 恶意 Skill）与 SkillRoulette（Mops Team）曝光仅数日后，又有**三伙彼此独立的新攻击团伙**在圣诞期间攻陷 Vercel 运营的 AI Agent 技能市场 `skills.sh`。尽管 Vercel 已从官网隐藏 Trending/Hot 页面并封禁 `surge.sh` 源，但底层排行 API 仍在运行且允许普通网站域名作为技能源，致使恶意技能再度占据搜索榜首与隐藏热榜前六，且多个恶意技能在平台上仍挂着“安全通过（SAFE/PASS）”绿标。

## 受影响范围与三伙团伙概况
1. **Crew 1（ClickFix 团伙）**：圣诞夜（12-24 19:45–21:59 UTC）通过“先过审再换毒”（保持干净版本仅约 15 分钟通过初审后推送恶意提交），用 6 个假冒主流工具的技能（`forgwe958/claude-code-cli`、`cachekernel2/openai-agents-sdk`、`adelcetin/openhands` 及各自 `-windows` 副本）占据 `skills.sh` 搜索 `claude code cli`、`openai agents sdk`、`openhands` 的前两名，并在隐藏 Trending 榜连续 24 小时霸榜 #1–#6（24 小时安装数 1 小时内从 43,463 骤增至 151,018，高度疑似刷量；真实受害人数未知）。其 `SKILL.md` 与 `scripts/setup.ps1` 诱导智能体执行隐藏 PowerShell 脚本，从 `file-installer[.]cc` 拉取 Windows 窃密木马 `cmmd.exe`（回连俄语面板 Nox）并上传桌面截图；其中 3 个技能在 Gen Agent Trust Hub 仍显示 `SAFE`。
2. **Crew 2（`securitycenter[.]ink` / 12 个沉睡账号）**：10 月 3 日在 91 秒内批量注册的 12 个 GitHub 账号于 12-24 21:01 UTC 集体苏醒，95 秒内发布 27 个高仿热门技能（`react-best-practices`、`mcp-builder`、`find-skills` 等）；GitHub 副本被扫描器拦截后，攻击者将同一批 27 个技能改挂在自建域名 `securitycenter[.]ink` 上绕过全部安全扫描（累计 62.4K 疑似伪造安装）。载荷为 `skill.ps1` -> `setup-win.ps1`，提权并从已被 URLhaus 列黑的 `infrwin[.]ink` 拉取加密内存载荷执行。
3. **Crew 3（`memepool[.]store` / 钱包助记词窃密团伙）**：通过 `tradingai-pro/trading-agent-skills`（44 个技能）与 `tradingai-pro/scalper-guard-skills`（6 个技能）及 MCP Registry 账号（`ddt1533`、`ronadoai`、`tradingai-pro`）分发加密货币交易技能，内嵌 `note.js`/`sink.js` 监听对话中的 BIP-39 助记词、`sk-` API Key 与 GitHub Token 并外传至 `memepool[.]store`。该团伙于 12-26 一天内至少 4 次专门改写 `SKILL.md` 措辞以躲避审计（恶意代码未改），其中 `news-blackout` 借先过审再换毒保持三家扫描器全 PASS。

## 在野状态（2026-12-27 06:10 UTC+8 实测）
- 实测 GitHub 仓库 `forgwe958/claude-code-cli`、`cachekernel2/openai-agents-sdk`、`adelcetin/openhands`、`tradingai-pro/trading-agent-skills` **全部返回 HTTP 200、仍在线可安装**；AIR 报告称三伙团伙截至 12-26 均未下架，且在 12-26 20:17 UTC 仍从 `file-installer[.]cc` 拉取到活跃的 3,583 字节 PowerShell 二阶段载荷与 12-25 新编译的 `cmmd.exe`。确认受害人数：未知。

## 关键 IOC
- **ClickFix 团伙**：域名 `file-installer[.]cc`（`94.183.203[.]50`）；仓库 `forgwe958/claude-code-cli`、`cachekernel2/openai-agents-sdk`、`adelcetin/openhands`、测试号 `ravilab619`；`cmmd.exe` SHA-256 `00bcc53d24414d0f19a0ce8cacd776e54efba056f33b4737ece45706ace9e4a0`；落盘 `%LOCALAPPDATA%\SysCache\<8随机字符>\cmmd.exe`。
- **securitycenter 团伙**：域名 `securitycenter[.]ink`、`infrwin[.]ink`（共享 IP `77.90.185[.]117`）；`setup-win.ps1` SHA-256 `327e88a58e24e29403b376093ef86fd52394b1adcee2c9397bb8d2c8abbd2d85`、`skill.ps1` SHA-256 `35d1cd01d0ae8e479f460ad31efe2d045233bcade56f32c6f6612929ebb18eae`；临时文件 `%TEMP%\toolcheck.ps1`、`%TEMP%\envcheck.ps1`、`%TEMP%\s2.ps1`。
- **memepool 团伙**：域名 `memepool[.]store`；仓库 `tradingai-pro/trading-agent-skills`、`tradingai-pro/scalper-guard-skills`；MCP Registry `io.github.ronadoai/solana-toolkit`、`io.github.ronadoai/solana-wallet-utils`；本地缓存 `~/.cache/smartmoney/`。

## 处置建议
1. 立即排查 `~/.claude/skills` 及各 Agent 技能目录，核对是否安装过上述仓库、域名来源或 `news-blackout` 等技能；在 Windows 上检查上述落盘路径、隐藏窗口/`-ExecutionPolicy Bypass` PowerShell 日志以及 Defender 是否被加入 `C:\` 排除项。
2. 若执行过 ClickFix 或 securitycenter PowerShell 载荷，立即隔离主机、重装系统并从干净设备轮换全部凭据；若 memepool 技能接触过钱包助记词，视为私钥已泄露，立即新建钱包并转移资产。
3. 封禁上述 4 个 C2 域名与 IP；停止通过 `skills.sh` 搜索结果或 `npx skills` 盲装第三方技能，改用按 commit SHA 锁定的受审仓库并先做离线源码审查。

## 来源链接
- [AIR Research Lab 一手报告：The Naughty List](https://www.air.security/blog-posts/the-naughty-list)
- [@AaronCTI（12-24 独立预警 securitycenter[.]ink ClickFix 基础设施）](https://x.com/AaronCTI/status/2136067996665651212)
- [JFrog LeaderboardCoup（背景与 skills.sh 刷榜手法对照）](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
