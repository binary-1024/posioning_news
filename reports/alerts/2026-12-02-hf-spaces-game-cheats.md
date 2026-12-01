# 重大事件：JFrog 发现 3,501 个 Hugging Face Spaces 冒充游戏外挂投放窃密木马

- 首次收录：2026-12-02 06:10 UTC+8（日报），JFrog 于 2026-12-01 披露
- 概述：3,501 个 HF Spaces 与 1,559 个 GitHub 仓库以 Roblox 等游戏外挂为诱饵，引导用户到外部“已验证发布页”，通过 ClickFix（Win+R 粘贴 PowerShell）或带密码 ZIP 投放 Windows 窃密程序（浏览器密码/cookie、Steam/Roblox 会话、剪贴板、截图）；同一批账号下还有 201 个模型仓库。
- 平台处置：JFrog 更新称 HF 已禁用相关 Spaces；据 THN 报道，GitHub 此前已下架约 500 个早期仓库。
- 受害规模：未知（3,501 为诱饵页数，不是感染数）。
- 性质：把模型中心当作分发渠道；载荷不托管在 HF，也不是模型权重投毒。
- 处置建议：HF Space 不应要求运行 PowerShell 或下载带密码 ZIP；拦截报告中的域名 rateclue[.]com；排查近期从此类页面下载的“外挂/脚本工具”。
- 来源：[JFrog Security Research](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)、[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)
