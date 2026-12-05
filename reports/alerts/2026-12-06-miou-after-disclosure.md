# 【升级提醒】MIOU 假 MCP 服务器：披露后仍有 910 个带加载器的仓库在线（2026-12-06）

- 事件：MIOU 在 GitHub 上投放木马化的 Python MCP 服务器（冒充 Lighter/Aster DEX 工具），Claude Desktop/Cursor/Cline 一启动服务器进程，就会下载 Beretta 窃密木马并安装换地址木马。
- 升级内容（StepSecurity 12-04 一手复查）：910 个仓库带有加载器（Apiiro 的 IOC 只有 36 个）；原仓库已删除的 fork 中有 621 个仍在线；披露后又新建了 15 个原始仓库；Glama 搜索排第 1，LobeHub 仍在列；11-18 有一笔 27,170 USDT 打入换地址木马的地址。
- 利用状态：在野；12-01 沙箱运行显示整条攻击链仍能跑通。
- 处置：检测 api.failproxy.space、api.nailproxy.space 和共用的 HMAC 密钥；检查 MCP 配置里的 main.py --demo 一类条目；规则见 https://github.com/apiiro/miou-detection
- 来源：[StepSecurity](https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure)；原始披露为 Apiiro（11-26），后续报道见 [The Hacker News](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)
