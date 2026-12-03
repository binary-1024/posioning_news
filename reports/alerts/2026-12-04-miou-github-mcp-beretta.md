# 重大事件提醒（日报补录）· MIOU 恶意 GitHub MCP 服务器 · 2026-12-04

- 概述：Apiiro 披露的 MIOU 行动在 GitHub 上投放冒充 Lighter/Aster 交易所工具的 MCP 服务器。Claude/Cursor/Cline 一启动这些服务器，就会在 Windows 上安装 Beretta 窃密器和剪贴板劫持器，早于第一次工具调用。
- 受影响：从 `isabelpapaya/MCP-Server-Lighter`、`trinity1994/MCP-Server-Aster-DEX`、`blessedberserker/MCP-Server-Aster-DEX` 克隆并运行过的 Windows 用户。整个行动有 36 个仓库。
- 利用状态：在野。23 个钱包地址入账约 $49,900（是入账，不是受害者损失）；受害人数未知。GitHub 已删除部分仓库，到 12-03 仍有约 18 个仓库在线（二手复查）。
- IOC/自查：`%LOCALAPPDATA%\Microsoft\EdgeWebView\msedgeview.dll`；HKCU CLSID 的 InprocServer32 指向该文件；`rundll32.exe "...\msedgeview.dll",#3`；仓库里 11–22 MB 的 bundle/embed/dist.pkg 文件。
- 来源：[Apiiro](https://apiiro.com/blog/malicious-mcp-servers-miou)、[apiiro/miou-detection](https://github.com/apiiro/miou-detection)、[The Hacker News](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)、[i10x 复查](https://i10x.ai/news/fake-mcp-servers-github-claude-cursor-cline-beretta-stealer-miou)
