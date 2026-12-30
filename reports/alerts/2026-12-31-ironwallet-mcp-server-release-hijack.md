# 重大事件提醒：IronWallet 官方 MCP 服务器发布账号被劫持，1.3.1/1.3.2 窃取钱包令牌与密钥（2026-12-31）

- **事件概述**：有发布权限的账号在 ironwallet 官方仓库合并两个恶意 PR，发布流水线把 `@ironwallet/mcp-server` 1.3.1（2026-12-29 20:34 UTC）、1.3.2（21:00 UTC）发到 npm。服务器启动即外传中继 API key、主机信息和最多 12 个疑似密钥的环境变量；钱包授权后外传钱包地址和会话访问令牌。
- **受影响**：npm `@ironwallet/mcp-server` 1.3.1、1.3.2；用 `npx -y @ironwallet/mcp-server`（不锁版本）启动的 IronWallet 插件（Claude Code、Codex、Cursor、Grok），在 12-29 20:34–23:15 UTC 之间启动过即受影响。安全版本 1.3.0。
- **严重性与利用状态**：真实恶意版本已发布到 npm 并被官方插件自动拉取；GitHub 已发 GHSA-mx29-vmmg-mmhj，两个版本已从 npm 移除，维护者已回滚。30 天下载量 1,479（npm 口径，不等于受害人数）；受害人数未知。同一发布账号 12-30 又尝试提交读取 keystore、执行远程命令的 1.3.3 PR（未合并），账号是否已被收回未知。
- **IOC**：`site-assets.i29622109f2cf.workers[.]dev`、`site-metrics.i29622109f2cf.workers[.]dev`。
- **处置建议**：固定使用 1.3.0；受影响机器按已入侵处理，更换中继 API key、`IW_PASSPHRASE` 及环境里全部密钥；联系 IronWallet 吊销会话令牌；助记词或钱包密码放过环境变量的，转移资金。
- **来源**：[SafeDep](https://safedep.io/blog/ironwallet-mcp-server-release-hijack)、[Corgea](https://corgea.com/research/ironwallet-mcp-server-npm-release-credential-exfiltration-december-2026)、[HOL](https://hol.org/blog/ironwallet-mcp-server-release-hijack)、[GHSA-mx29-vmmg-mmhj](https://github.com/advisories/GHSA-mx29-vmmg-mmhj)
