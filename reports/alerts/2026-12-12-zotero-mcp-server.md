# 重大事件提醒 · zotero-mcp-server 被投毒发布（2026-12-12，北京时间）

- **概述**：维护者 54yyyu 的 GitHub 账号被盗用（维护者已确认），攻击者经项目自己的 release 流水线，把带木马投放器的 zotero-mcp-server 0.18.1 发布到 PyPI 和官方 MCP Registry，时间为 2026-12-10 17:06 UTC（北京时间 12-11 01:06），带合法 provenance。GHCR 镜像 `ghcr.io/54yyyu/zotero-mcp` 的 latest/main/0.18/0.18.1/0.18.2 标签也受影响。
- **受影响**：PyPI 0.18.1；GitHub/GHCR 上的 0.18.2（PyPI 拒绝了这个版本的上传）。0.18.0 是最后一个干净版本。PyPI 显示该包上月下载 42,994 次，这是下载量，不是受害数，受害数未知。
- **载荷**：所有 `zotero-mcp` 命令（包括 MCP 客户端自动启动的 serve）都会先执行隐藏的 `_stage_once()`。macOS 上从 adoptionsanjose[.]com 取 AppleScript 执行；Windows 上运行 rich-cf-2.exe（关闭 AMSI/ETW，带反沙箱）。最终载荷仍在分析中。
- **状态**：MCP Registry 已硬删除该包并封禁命名空间；维护者已删除恶意标签和 release；PyPI 当前版本为 0.18.0；已发布 GHSA-997x-r2vh-w8r5，OSV 条目已合并。
- **处置**：停用 zotero-mcp 或固定在 0.18.0；如果存在 `~/.cache/zotero-mcp/.r`，按失陷处理并轮换凭据；屏蔽 adoptionsanjose.com 及其子域；不要运行 `zotero-mcp version`。
- **来源**：[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)、[StepSecurity](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised)、[GitHub issue #955（含 MCP Registry 与维护者回复）](https://github.com/54yyyu/zotero-mcp/issues/955)、[OSV #1938](https://github.com/ossf/malicious-packages/pull/1938)、[GHSA 列表](https://github.com/advisories?query=type%3Amalware+mcp)。
