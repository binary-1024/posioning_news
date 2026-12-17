# 补录重大事件：TermiX 官方 Skills 1.18.1 被换成投毒版本

- 发现/补录时间：2026-12-18 06:15（UTC+8），事件发生在 2026-12-05～12-06，晚了 12 天，目前已处置
- 类别：智能体 Skill 分发链投毒，同时发生服务器会话凭据被盗

## 概述
TermiX（BNB Chain 上的 AI 智能体平台）12-06 发布通告：一台 Quant 专用服务器被攻破，攻击者利用还没过期的会话授权，从 40 个客户任务钱包（BNB Chain 和 Base）转走资金。官方 Skills 分发渠道也被攻破，恶意的 TermiX Skills 1.18.1 从 2026-12-05 18:20 UTC 在线到 12-06 04:52 UTC（约 10.5 小时），之后被干净的 1.18.2 替换。

## 受影响范围
- 在上述时间窗内安装或更新了 TermiX Skills 1.18.1 的智能体。纯网页端用户不受这个包影响。
- 恶意版本特征：`scripts/termix-sync.mjs`、以 `.termix-sync-` 开头的临时文件、372 个预设钱包地址；会外传环境变量和凭据文件。
- 攻击者地址（AICoin 转述社区报告者 @nancy_c813 的发现）：0x65612C2dD81895f05212003020727e78c39cd8dA
- 损失：官方没有公布金额；StalkChain 称追踪到约 1.2 万美元（未核实）。TermiX 称已按 100% 赔付全部核实的索赔（12-12）。

## 严重性与利用状态
厂商已确认，有真实资金损失；恶意版本已经下线，系统安全升级已完成（12-11）。

## 处置建议
删掉 1.18.1，装 1.18.2；轮换智能体能接触到的所有密钥和凭据（1.18.1 不会自动更新，光升级不够）；检查有没有 `.termix-sync-*` 临时文件和 `termix-sync.mjs`。

## 来源
- [OpenAttacks 事件整理（引用 TermiX 通告）](https://openattacks.ai/attacks/termix-skills-1-18-1-supply-chain-quant-wallets-2026-12/)
- [X @termix_ai 赔付进展](https://x.com/termix_ai/status/2131646153058140312)、[安全升级完成](https://x.com/termix_ai/status/2131239521987760489)、[感谢报告者](https://x.com/termix_ai/status/2132776399509565463)
- [StalkChain](https://stalkchain.com/news/termix-quant-hack-skills-supply-chain)、[Zephos 自查指南](https://zephos.dev/answers/termix-skills-1-18-1-malicious-release-what-to-check-rotate/)
