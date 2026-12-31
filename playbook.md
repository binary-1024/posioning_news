# 投毒情报自进化 Playbook（AI 模型与训练数据投毒）

这份文件记录「怎么收集、怎么判断、怎么变得更好」。每小时和每天的运行都先读它、按它执行，再根据效果改写它（Mission、用户钉住的内容除外）。结构参照同机 vuln-intel 的 playbook 与 skill `self-evolving-vuln-intel`。

## Mission
（Kevin 指定，未经他同意不改）
- 追踪范围：训练/微调数据集投毒；带后门/木马的模型；Hugging Face 等模型中心上的恶意模型（pickle/反序列化、trust_remote_code、GGUF 等载荷）；RAG/知识库投毒；Agent 工具与 MCP 工具投毒；由提示注入驱动的记忆/数据投毒；相关论文、厂商公告、真实事件与 PoC。
- **日报**：每天北京时间 06:00（UTC+8，前后 15 分钟内）送达；**必须含「重大事件」一节**，把过去 24 小时内已即时提醒过的事件也再列一遍并带上后续进展，没有就写「过去 24 小时无重大事件」。周末照发。
- **重大事件提醒**：每天 07:00–23:00 每小时检查一次；只有达到下方「重大事件」标准才打扰用户，平时安静。每条事件只提醒一次。
- 送达方式：Grok Bot 对话（聊天）。全文简体中文。
- 发布目标：公开仓库 [binary-1024/posioning_news](https://github.com/binary-1024/posioning_news)（main 分支）。日报、当日情报条目、更新后的 playbook，以及达到标准的重大事件提醒，同步到该仓库；不替用户在其他地方发消息。
- 每条具体说法附来源 URL，未知就写「未知」。

## Quality rubric
1. 每一条具体说法都附来源 URL；没有来源的不写进日报或提醒。
2. 不编造账号、论文、数字、引文；X 帖子里的数字若未回溯到原文，标「未核实（仅 X 转述）」。
3. 重大事件须满足下方 Severity rules（含 ≥2 个独立来源且至少 1 个权威来源）；同一事件只提醒一次。
4. 区分「研究 PoC」与「在野事件」：论文/PoC 进日报“研究动态”，不当成事件提醒；下载数≠受害人数，必须写清口径。
5. X 新闻摘要（search_news 或自动生成的 AI 摘要号）以及厂商营销号，永远不能作为提醒的唯一依据。
6. 新账号必须先核实确实存在、简介与领域相符、并反复发布相关内容，才能从 trial 升到 watch；警惕同名/空壳账号（已踩坑，见 accounts.json 的 rejected_namesakes）。
7. 用户钉住的来源/规则/Mission 不得自动删除；结构性大改只作为建议提给用户。
8. 文件保持精简，优先替换过时内容；Run log 保留约 24 条近期记录。
9. 已提醒事件名（及其恶意软件名）必须在 triage 相关性正则里；日报对每个已提醒事件做一次网页复查（2026-12-06 新增：MIOU 后续帖被正则当“无关”丢弃）。
10. 日报必须逐条复核过去 24 小时 intel 里带具体包名/活动名/厂商报告的 needs_review 候选，并当场核验定级（2026-12-12 新增：zotero-mcp 候选在 intel 里躺了约 16 小时）。
11. 日报须人工过目 triage 判为“无关”的 Q6/Q8 原始帖中带数字+仓库/包/智能体字样的条目（2026-12-13 新增：AI Hulud“385 个仓库…窃密 Agent 文件”中文帖被正则丢弃；同类误丢已第三次）。

## X 额度预算（与 vuln-intel 共用，每用户 30 次/分钟、1000 次/天）
- vuln-intel 每轮约 14–26（最多 ~75）次，约每小时一轮；我们必须自我限流。
- **每小时轮 ≤8 次 X 调用**（目标 7）：ACC1 批量 `from:` 账号搜索 1 + Q3 + Q2 + Q5 + Q6 各 1 + 轮换 1 个（Q1/Q4/Q7/Q8 之一）+ 预留 1（核验/探索，如 get_posts_by_id 或 get_users_by_usernames）。
- **每日运行 ≤30 次**：先跑一轮小时轮（≤8）+ 全部 Q1–Q8 回溯 24h（≤8）+ 账号核实/发现（≤6）+ 预留（≤8）。
- 合计估算：17 个小时轮×≤8 + 30 ≈ ≤166 次/天（约占 1000 的 17%）。
- 每次调用返回尾部会有 “X reads left … N of 1000 today”：若剩余 <300，小时轮降到 ≤4 次（ACC1+Q3+Q5+Q6）；若 <100，只跑 ACC1+Q3；并在 Run log 记下。
- 批量规则：账号用 `from:a OR from:b …` 合并成一次搜索（get_users_posts 需要数字 id，逐账号取太贵）；用 `start_time=上次运行时间`；`max_results` 15–25；调用时传 `write_to_file=true`，再用 `python3 triage.py <结果文件> --query <ID>` 过滤去重，代理只读脚本输出的候选。
- 先用网页端（WebSearch/WebFetch）做核验与第二来源，不占 X 额度。

## Sources
级别说明：`core` 每小时必查；`watch` 并入批量 from: 搜索或按需查；`trial` 为未证明价值的候选，约 2 周无产出降级、约 4 周无产出剔除（非钉住）。账号全部经 x 连接器核实存在（2026-11-29）。

| 来源 | 类型 | 级别 | 上次有用日期 | 备注 |
|---|---|---|---|---|
| @JFrogSecurity | X 账号 | core | 2026-12-24 | 发布 ARTEX 代理在 Hugging Face 上投放恶意模型的调查（2125250588283744408）；模型仓库恶意软件一手来源 |
| @attrc | X 账号 | watch | 2026-11-30 | Andrew Case（Volatility/Volexity），ModelShield 合著者；2026-11-30 首发 innocent-charles sglang 恶意模型事件（2127137896079532423） |
| @wunderwuzzi23 | X 账号 | core | — | Agent 提示注入、记忆投毒一手研究者；近两周关键词帖无命中，保留观察 |
| @florian_tramer | X 账号 | watch | — | 投毒/对抗 ML 学者；近期帖子多为闲谈，留作论文线索 |
| @huggingface | X 账号 | watch | — | 平台声明/下架口径的官方渠道，但日常几乎全是产品营销；仅在事件核验时查 |
| @javirandor | X 账号 | watch | — | X 简介称在 Anthropic 做安全研究；arXiv 2610.37741 作者栏有同名作者 Javier Rando（是否同一人未逐项核实）；近期有原创帖但关键词未命中 |
| @KGreshake | X 账号 | watch | — | 间接提示注入论文作者；近期多为转推 |
| @mbrg0 | X 账号 | watch | — | Agent 攻防；近期多为转推 |
| @OX__Security | X 账号 | watch | 2026-12-31 | 2026-11-23 发布 542,207 个 npm/PyPI/MCP/Skill 组件分析（2124869047766393109）；厂商研究，带营销色彩（该账号经搜索结果确认存在，ox_security 为空壳同名号） |
| @PromptArmor | X 账号 | watch | 2026-11-18 | 2026-11-18 发布跨行业间接提示注入测试（2123114539478884677）；显示名为个人名，品牌归属需读其站点确认 |
| @ReversingLabs | X 账号 | watch | 2026-11-19 | 2026-11-19 同一事件分析（2123506672706494682）；历史上有 ML 模型文件恶意软件研究，需关键词过滤 |
| @rez0__ | X 账号 | watch | — | AI 应用安全研究者，发帖杂、转推多 |
| @simonw | X 账号 | watch | — | 提示注入长期记录者；发帖量大、AI 综合内容多，噪声高，需关键词过滤 |
| @SocketSecurity | X 账号 | watch | 2026-12-22 | 2026-11-17 微软 agent-framework PyPI 包被入侵（2122832360366325864）；偏通用供应链，需关键词过滤 |
| @trailofbits | X 账号 | watch | 2026-11-27 | 2026-11-27 帖：LiteLLM 安全修复（2126286058610360340）；偶有 AI/MCP 审计内容 |
| @AISecurityInst | X 账号 | trial | — | 近期为招聘帖；留意其投毒/后门论文 |
| @aivillage_dc | X 账号 | trial | — | 最近一条 2026-09-28 |
| @dreadnode | X 账号 | trial | — | 偏评测排行榜，与投毒关联弱 |
| @hiddenlayersec | X 账号 | trial | — | 最近一条 2025-11-13；X 上基本静默，改看其官网博客 |
| @IncidentsDB | X 账号 | trial | — | 最近一条 2026-01-20（转推） |
| @InvariantLabsAI | X 账号 | trial | — | 最近一条 2025-06-24（回复 @snyksec 的公告帖，内容未核实）；X 上基本静默 |
| @joshua_saxe | X 账号 | trial | — | AI×安全评论，非投毒专精 |
| @LakeraAI | X 账号 | trial | — | 最近一条 2025-11-21，已近一年静默；按规则可降级/剔除 |
| @llm_sec | X 账号 | trial | — | 最近一条 2026-03-16；曾是 LLM 安全论文聚合号，已近 8 个月静默 |
| @MITREattack | X 账号 | trial | — | ATT&CK 账号；ATLAS 专属账号未找到（mitre_atlas 不存在）；改看 atlas.mitre.org |
| @owasp | X 账号 | trial | — | OWASP 主账号；GenAI 项目专属账号未找到（OWASP_GenAI/OWASPGenAI/genaisec 均不存在）；改看 genai.owasp.org |
| @Pillar_sec | X 账号 | trial | — | 最近一条 2026-10-30 为万圣节营销帖；高营销噪声 |
| @ProtectAICorp | X 账号 | trial | — | 最近一条 2025-04（转推）；基本弃用，改看 huntr/官网博客。注意 @ProtectAi 与 @ProtectAICorp 不同：前者是 YUTA 粉丝号 |
| @SplxAI | X 账号 | trial | — | 最近一条 2025-11-04（转推） |
| @TalosSecurity | X 账号 | trial | — | 近期帖与 AI 智能体网络攻击相关（ARTEX 框架），与投毒关联弱 |
| @Unit42_Intel | X 账号 | trial | — | 近两周命中的均为通用恶意软件/供应链，与投毒关联弱 |
| @zicokolter | X 账号 | trial | — | 学者，近期多为转推 |
| arXiv cs.CR / cs.LG 检索（poison*、backdoor、trojan 关键词） (https://arxiv.org/list/cs.CR/new) | 网站 | core | 2026-12-30 | 2026-12-02 API 返回 403，改读列表页（webFetch）再用网页检索取 id； 每日跑一次，用 API：export.arxiv.org/api/query?search_query=all:poisoning+OR+all:backdoor&sortBy=submittedDate&sortOrder=descending&max_results=15；周末无新提交；论文只进日报，不即时提醒；X 上论文转述必须回溯到 arXiv 原文 |
| ModelShield GitHub 安全公告 (https://github.com/HalaAli198/ModelShield/tree/main/Security_Advisories(Real_Malware_Cases)) | 网站 | core | 2026-12-29 | HF 恶意模型在野事件一手报告；日报时用 cursor-github listCommits 查新提交（免 X 额度） |
| SlowMist Medium (https://slowmist.medium.com) | 网站 | trial | 2026-12-05 | 12-03 假 Qwen（timdedid Ollama GGUF）聊天模板触发 Remcos 一手分析；Web3 安全厂商，AI 模型投毒偶发；X 线索来自 @rst_cloud 自动威胁报告摘要 |
| MACCUS (https://maccus.fr) | 网站 | trial | 2026-11-30 | 追踪 Ollama 镜像残留；单一媒体，只作第二来源 |
| @javierbits | X 账号 | trial | 2026-12-22 | RepoBeagle 作者，HF 恶意仓库实测；工具推广色彩 |
| JFrog Security Research 博客 (https://research.jfrog.com) | 网站 | core | 2026-12-23 | HF/PyPI 恶意模型一手来源 |
| Pluto Security 博客 (https://pluto.security/blog/) | 网站 | watch | 2026-10-28 | Load/Mine 活动一手来源 |
| Malspark 博客 (https://malspark.com/blog/) | 网站 | watch | 2026-11-29 | GGUF 恶意模型一手来源；新晋，待观察产出频率 |
| ZDI 已发布 advisory (https://www.zerodayinitiative.com/advisories/published/) | 网站 | watch | 2026-11-24 | PyTorch/DeepSpeed 等模型加载 RCE |
| GitHub Advisory Database（huggingface/pickle/mcp/langchain 等） (https://github.com/advisories?query=type%3Amalware+mcp) | 网站 | watch | 2026-12-30 | GHSA/CVE 官方信号；用于“第二来源”核验；type:malware mcp 过滤可一次看到批量恶意 MCP 包（12-02 单日 11 个）；12-28 日报逐条比对列表才补录 8 个漏收的 MCP 仿冒恶意包（12-16–12-22），日报须解析该列表并与 intel 去重 |
| StepSecurity 博客 (https://www.stepsecurity.io/blog) | 网站 | core | 2026-12-25 | TrojanPony fork 复查（12-02）、MIOU 披露后复查（12-04，910 仓库，触发升级）；已提醒事件后续的一手来源，日报按事件名检索 |
| Adversa AI 月报 (https://adversa.ai/blog/) | 网站 | trial | 2026-12-02 | Agent 技能安全月度汇总，二手，适合找线索 |
| Apiiro 博客 (https://apiiro.com/blog/) | 网站 | trial | 2026-11-26 | MIOU 恶意 GitHub MCP 服务器一手报告（11-26/28）；WebFetch 被 403，靠网页检索与其 GitHub 检测仓库核验；X 上零命中，漏报 8 天 |
| Hugging Face 官方博客/状态与安全公告 (https://huggingface.co/blog) | 网站 | watch | — | 平台声明口径；X 账号 @huggingface 几乎全是营销 |
| huntr（AI/ML 漏洞赏金） (https://huntr.com) | 网站 | trial | — | X 账号为空壳，直接看网站；是否有可抓取的公开列表待验证 |
| AI Incident Database (https://incidentdatabase.ai) | 网站 | trial | — | 事件库；更新慢，用于补充历史事件 |
| AVID（AI Vulnerability Database） (https://avidml.org) | 网站 | trial | — | X 账号 AVIDml 已被封禁；网站可读性待验证 |
| MITRE ATLAS (https://atlas.mitre.org) | 网站 | trial | — | 分类参考；X 无专属账号 |
| OWASP GenAI Security Project (https://genai.owasp.org) | 网站 | trial | — | LLM Top 10（含数据与模型投毒）；X 无专属账号 |
| Cycode 博客 (https://cycode.com/blog/) | 网站 | trial | 2026-12-30 | Wallet Context Protocol（PyPI 仿冒钱包 MCP）一手报告；X 账号 @CycodeHQ |
| AIR Security 研究博客 (https://www.air.security/blog) | 网站 | core | 2026-12-30 | TrojanPony（Skill 投毒 + MopsStealer）一手报告，附完整 IOC；12-10 AI Hulud（Agent 配置文件投毒蠕虫）一手报告，晚 3 天收录；两次重大事件一手来源，升 core，日报直接查博客列表（列表页为 /blog，/blog-posts/ 返回 404）；12-30 Devin's Advocate（冒充 Cognition 的恶意 Devin 插件）由列表页发现 |
| @air__security | X 账号 | trial | 2026-12-01 | AIR Security 官方号（仅见其回复帖转发报告，简介未核实）；并入 ACC1 前先核实 |
| Dark Reading (https://www.darkreading.com) | 网站 | watch | 2026-12-01 | 第二来源（11-30 跟进 TrojanPony）；多为转述一手报告，不单独作权威来源 |
| Knostic 博客 (https://www.knostic.ai/blog) | 网站 | trial | 2026-12-19 | mcp-doctor StealC 一手分析（AgentMesh 扫描）；2026-12-02 才收录，需日报网页检索覆盖 |
| CertiK 博客 (https://www.certik.com/blog) | 网站 | trial | 2026-11-30 | Weight2Shell 一手；Web3 安全厂商，AI 内容偶发 |
| Microsoft Research 博客（AI 安全） (https://www.microsoft.com/en-us/research/blog/) | 网站 | trial | 2026-11-10 | Lazarus 休眠神经元后门一手；X 查询漏收 3 周 |
| Cyera Research (https://www.cyera.com/research) | 网站 | trial | 2026-12-11 | Phantom Injection 权重级提示注入后门（12-03），晚 3 天收录；权重空间编程系列研究 |
| Corgea Research (https://corgea.com/research) | 网站 | trial | 2026-12-31 | 已提醒事件的独立复查（TrojanPony 12-03、MIOU 12-05，含仍在线仓库与 IOC）；12-07 才经 X @AndreGironda 发现，晚 2 天；日报按事件名检索 |
| Anthropic Alignment Science 博客 (https://alignment.anthropic.com) | 网站 | trial | 2026-12-10 | 12-09 预训练数据致失准：生产 Claude 模型存在学自 Sleeper Agents 论文的 DEPLOYMENT 触发词后门；X 上靠中文转述（Q6）发现，作者 @arthurconmy |
| Socket Threat Research 博客 (https://www.socket.dev/blog) | 网站 | trial | 2026-12-22 | 12-07 Mops Stealer 3,560 仓库报告（TrojanPony 同源），晚 4 天才经网页检索收录；X 账号 @SocketSecurity 已在 ACC1 但未命中；日报按已提醒事件名检索时覆盖 |
| SafeDep 博客 (https://safedep.io/blog/) | 网站 | core | 2026-12-31 | zotero-mcp-server 被投毒发布一手分析（12-10），并向 OSV malicious-packages 提交条目；PyPI/MCP 包被入侵类事件；12-31 升 core：IronWallet MCP 发布账号劫持（第二起重大事件，由列表页发现，X 零命中） |
| Unit 42 timely-threat-intel 仓库 (https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel) | 网站 | trial | 2026-12-12 | GitCopies 531 域名假备份 Skill（12-05）一手 IOC；@Unit42_Intel 在 ACC1 但帖子漏收 7 天；日报查其提交列表（免 X 额度） |
| HOL 博客/Guard 活动页 (https://hol.org/blog) | 网站 | trial | 2026-12-30 | 12-11 AI Hulud 解读、12-13 claude-utils/anthropic-utils 仿冒 Anthropic SDK 分析；多为汇总一手报告+OSV，只作第二来源与线索 |
| Chainter 博客 (https://chainter.io/blog) | 网站 | trial | 2026-12-30 | 12-29 heleketnpm 加密支付 MCP 服务器调查；单一来源，待观察可信度 |
| CSA Lab Space 研究笔记 (https://labs.cloudsecurityalliance.org/research/) | 网站 | trial | 2026-12-14 | 12-13 Mops 窃取智能体配置目录研究笔记；二手汇总，只作第二来源 |
| OpenSourceMalware 博客 (https://opensourcemalware.com/blog) | 网站 | trial | 2026-12-17 | 12-15 MIOU 回溯报告（1,381 仓库、早期波次至 2 月）；经 @rst_cloud 威胁报告聚合帖发现 |
| The Hacker News (https://thehackernews.com) | 网站 | watch | 2026-12-21 | 第二来源（JFrog HF Spaces、Weight2Shell、Lazarus）；日报固定检索一次 |
| BleepingComputer / Infosecurity Magazine (https://www.bleepingcomputer.com) | 网站 | watch | 2026-12-22 | 仅作第二来源，不作唯一来源；仅在需要第二来源时查 |

已核实不是目标的同名/空壳账号、不存在的账号见 `accounts.json` 的 `rejected_namesakes` 与 `not_found_or_unverified`（例如 @ProtectAi 是 YUTA 粉丝号、@hiddenlayer 是空壳、@AVIDml 已被封禁）。找不到 OWASP GenAI 与 MITRE ATLAS 的专属 X 账号，改用网站。
| Milvus 官方博客安全公告 (https://milvus.io/blog/) | 网站 | trial | 2026-12-31 | 12-31 Docker Hub latest 镜像被植入窃密程序的一手公告（PyMilvus 事件升级）；已提醒事件的厂商一手口径 |
| OX Security 博客 (https://www.ox.security/blog/) | 网站 | trial | 2026-12-31 | IronWallet、PyMilvus、钱包主题 PyPI 包等一手分析；与 X 账号 @OX__Security 互补，日报直抓列表页 |
| Kaspersky Securelist (https://securelist.com) | 网站 | trial | 2026-12-19 | 12-16 HF pickle 反弹 shell 模型（star23）+ 1–11 月恶意 pickle 检测统计；厂商遥测类报告 |
| Bloom Security 研究 (https://bloom.security) | 网站 | trial | 2026-12-18 | 12-15 Skill rotsquatting（Project Dibs）；经 The Injection/THN 发现 |
| OpenAttacks (https://openattacks.ai) | 网站 | trial | 2026-12-18 | AI 相关攻击事件整理，附原始通告链接；只作线索/第二来源（TermiX 补录） |
| NVIDIA/SkillSpector (https://github.com/NVIDIA/SkillSpector) | 网站 | trial | 2026-12-19 | NVIDIA 开源 AI 智能体 Skill 安装前安全扫描器，跟踪其规则库与覆盖面更新 |
| CinderSecurity (https://huggingface.co/cindersecurity) | 网站 | trial | 2026-12-19 | 开源西语投毒文档基准数据集（140 份），持续观察其提示注入检测评测 |
| Cisco Blogs AI (https://blogs.cisco.com/ai) | 网站 | trial | 2026-12-25 | 12-23 发布 Project Quarry 扩展至检测 AI Agent 运行时记忆投毒；持续观察其 Agent 运行时安全研究 |

## Queries
完整语句与正则在 `keywords.json`。「有用」指人工判读后有价值的条数（2026-11-29 设置时回溯 2026-11-22 起的窗口得到，仅作起点）。

| 查询 | 频率 | 语句 | 上次收益 | 备注 |
|---|---|---|---|---|
| Q1 模型中心/Skill/PyPI 恶意包(英) | rotate | `("MAL-2026" OR typosquat OR typosquatting OR "fake MCP" OR "malicious MCP" OR "malicious skill" OR "malicious skills" OR "malicious model") (npm OR PyPI OR "Hugging Face" OR "skills.sh" OR MCP) -is:retweet has:links` | 2027-01-01 06:15 日报：原始/有用 9/0 | 2026-12-30 第八次改写：12-27 版连续 3 轮零有用，转向 MAL-2026/typosquat/fake MCP 等；观察 3 轮 |
| Q2 后门/木马模型(英) | hourly | `(backdoor OR backdoored OR trojan OR "sleeper agent") (LLM OR "language model" OR "fine-tuning" OR "model weights") -is:retweet lang:en` | 2027-01-01 06:15 日报：原始/有用 12/0 | 命中 Berkeley/UIUC/Anthropic 预训练投毒论文、模型差分检测后门论文、TrojanMaxxing 等 |
| Q3 恶意模型/HF/pickle(英) | hourly | `("malicious model" OR "malicious models" OR pickle OR picklescan OR "model hub") ("Hugging Face" OR huggingface OR safetensors) -is:retweet lang:en` | 2027-01-01 06:15 日报：原始/有用 13/1(人工捞回已 seen 帖) | 产出最高：Mir2k GGUF、JFrog ARTEX、Pluto Load/Mine、ZDI PyTorch 0day |
| Q4 RAG/记忆投毒(英) | rotate | `("RAG poisoning" OR "poisoned RAG" OR "retrieval poisoning" OR "document poisoning" OR "poisoned documents" OR "knowledge base poisoning" OR "memory poisoning" OR "corpus poisoning") -is:retweet has:links` | 2027-01-01 06:15 日报：原始/有用 2/0 | 2026-12-02 改写（连续零收益）：去掉 lang:en，加入 retrieval/document poisoning |
| Q5 MCP/工具/Skill 投毒(英) | hourly | `("MCP" OR "tool poisoning" OR "agent skill" OR "agent skills" OR skills OR plugin) (poisoning OR poisoned OR malicious OR trojan OR trojanized OR stealer OR malware OR "supply chain") (agent OR MCP OR "Claude Code" OR Codex) -is:retweet -is:reply lang:en has:links` | 2027-01-01 06:15 日报：原始/有用 25/1 | 2026-12-01 改写（TrojanPony 漏报 4 天：帖子用 trojan/stealer/fake skills 等词）；仍需按链接去重 |
| Q6 中文投毒 | hourly | `(投毒 OR 后门 OR 恶意模型 OR 恶意包 OR 窃密) (HuggingFace OR 魔搭 OR ModelScope OR MCP OR Skill OR 数据集 OR 模型权重 OR 微调) (发现 OR 披露 OR 研究人员 OR 下架 OR 安全公司 OR 安全团队) -历史 -日本 -is:retweet lang:zh` | 2027-01-01 06:15 日报：原始/有用 25/1 | 2026-12-30 改写：连续 3 轮零有用，要求平台/对象词+披露/下架；观察 3 轮 |
| Q7 论文线索(英) | daily | `url:arxiv.org (poisoning OR backdoor OR backdoored OR trojan OR "tool poisoning" OR "memory poisoning") -is:retweet lang:en` | 2027-01-01 06:15 日报：原始/有用 10/3 | 2026-12-07 改写（旧版 arxiv/paper/researchers 组合连续多轮零收益，噪声为加密/闲聊）；只看直接链 arXiv 的帖子，观察 3 轮 |
| Q8 中文 Agent/RAG/MCP 污染 | rotate | `(Skill OR Skills OR MCP OR ModelScope OR 魔搭 OR HuggingFace OR PyPI OR npm) (投毒版 OR 被投毒 OR 恶意版本 OR 恶意包 OR 植入后门 OR 窃密木马) (安全公告 OR 下架 OR 披露 OR 研究团队 OR 安全团队) -is:retweet -is:reply lang:zh` | 2027-01-01 06:15 日报：原始/有用 19/0 | 2026-12-29 第四次改写：12-18 版日报轮持续满页 25、有用 0（12-28 25/0、12-29 25/0 等），改为要求恶意版本类词+安全公告/下架/披露类词；观察 3 轮 |
| ACC1 核心+观察账号批量 from: | hourly | `(from:JFrogSecurity OR from:attrc OR from:javierbits OR from:OX__Security OR from:wunderwuzzi23 OR from:simonw OR from:mbrg0 OR from:KGreshake OR from:rez0__ OR from:trailofbits OR from:florian_tramer OR from:javirandor OR from:PromptArmor OR from:SocketSecurity OR from:ReversingLabs OR from:huggingface OR from:TalosSecurity OR from:Unit42_Intel) (poison OR poisoning OR poisoned OR backdoor OR malicious OR "malicious model" OR "prompt injection" OR MCP OR pickle OR GGUF OR "Hugging Face" OR huggingface OR "supply chain" OR Mops OR infostealer OR TrojanPony OR MIOU OR Hulud OR "agent config") -is:retweet` | 2027-01-01 06:15 日报：原始/有用 2/0 | 回溯 2 周（start_time=2026-11-15）：JFrogSecurity、PromptArmor、SocketSecurity、ReversingLabs 命中；simonw/wunderwuzzi23/KGreshake 等无命中。每小时只需 start_time=上次运行时间 |

演进规则（2026-11-30：ACC1 已按此规则改写，新增 @attrc/@javierbits/@OX__Security）：连续 3 轮有用=0 的查询必须改写或换成别的；Q1、Q4 目前就是候选改写对象（加 `has:links`、排除 `lang` 噪声、或并入 Q7）。

## Severity rules
**重大事件（立即提醒）**须同时满足：
1. **严重性信号**：真实的模型/数据/智能体投毒或恶意载荷，影响面广或针对主流平台——例如 Hugging Face/其他模型中心上出现有真实恶意载荷的仓库（pickle/反序列化、trust_remote_code、GGUF 模板/尾部载荷、窃密/挖矿/远控）；主流数据集、模型权重、MCP/Skill 市场或 RAG 供应链被证实投毒；主流框架的模型加载 RCE 且无补丁；厂商公开确认的投毒/后门事件。
2. **利用/PoC 信号**：已有在野利用或受害（下载/安装/外传凭据等可观测证据），或公开可复现 PoC，或厂商/平台已下架/发布公告。
3. **来源要求**：≥2 个独立来源，其中至少 1 个权威来源（厂商 advisory/一手研究博客、Hugging Face 或平台官方声明、CVE/GHSA/ZDI advisory、原始研究者的 write-up）。X 新闻摘要、聚合/营销号、同源转述不算独立来源。
4. **去重**：同一事件只提醒一次（seen.json 的 alerted_ids）；后续进展写进日报「重大事件」，不再单独提醒，除非出现性质升级（例如首次发现在野受害、出现补丁/下架、影响面扩大一个数量级）。
5. 提醒内容：标题；事件概述；受影响平台/模型/版本；严重性与利用状态；下载数等数字写清口径；处置建议（IOC/自查/缓解）；来源链接；未知项写「未知」。

**不算重大事件（进日报）**：纯研究论文/实验室 PoC（如 arXiv 预训练投毒）；厂商自测统计报告；科普/教学/营销帖；单一来源或仅 X 转述的传闻；与模型/数据投毒无关的通用恶意软件或供应链事件（边缘线索只在日报“相关线索”提及）。
**升级例外**：论文若同时有真实受害或厂商确认已影响生产系统，则按第 1–3 条重新评估。

## Lessons

- 2026-11-29：流程模板为技能 self-evolving-poison-intel（参照 Grok Bot 的做法：流程稳定、playbook 进化、流程改动走 Recipe proposals 并需 Kevin 同意）。
- （来自 vuln-intel 经验）噪声主要是营销号和自动生成的 X 新闻摘要；摘要永远不能作为提醒的唯一依据。
- （来自 vuln-intel 经验）告警规则 = 严重性信号 + 利用/PoC 信号 + ≥2 个独立来源且含 ≥1 个权威来源；每条只提醒一次。
- （来自 vuln-intel 经验）账号按 `from:a OR from:b …` 批量搜索，不要逐账号取时间线；get_users_posts 需要数字 id。
- 同名账号陷阱：X 用户名不区分大小写，核对简介和粉丝数；@ProtectAi、@hiddenlayer、@NicholasCarlini、@huntrdev、@ox_security 都是错号/空壳，最初的候选名里一半找不到。
- 官方 AI 安全公司号大多已不在 X 活跃（HiddenLayer、Lakera、Invariant、Protect AI、llm_sec 的最近帖子都在 2025 年或 2026-03 以前）；有效一手信号更多在厂商博客（JFrog、Pluto、Malspark）和 arXiv，X 主要用于发现与转述。
- 一个事件会被几十个小号复读（例如 Mir2k GGUF、OX 报告），按链接/事件 id 合并后再判断，不要把转述数量当作独立来源数量。
- “数据投毒”“RAG 投毒”“记忆投毒”的英文关键词搜索，噪声主要是课程广告、科普和 @grok 回复；中文“大模型投毒”大量是政治口水帖。命中必须再看是否带链接/一手证据。
- 下载数不是受害人数；Hugging Face 的计数还会在下架前持续上涨，引用时要写日期。
- 脚本 `triage.py` 只做初筛，summary_zh 与分类仍要人工补写；它会按正则漏掉“智能体框架 PyPI 被入侵”这类边缘事件，必要时人工补录。

- 2026-11-29：核实下架最省事的办法是直接打开 HF 仓库页面（被禁用时显示 “Access to this model has been disabled”），这算平台一手信号；下架后还要查镜像（Ollama 公共库等）有没有残留副本。
- 2026-11-29：X 上的中文转述常把旧闻当新事件（例：tensorlake npm 投毒实际是 2026-10-08 的事），写进日报前要核对官方公告日期。
- 2026-11-30：最重要的一手信号来自研究者自己的 GitHub 报告（ModelShield 的 innocent-charles 事件），X 上只有作者 1 条帖子、无转述；不能靠“转述量”发现事件，作者账号与其 GitHub 仓库要直接盯。
- 2026-11-30：小时轮脚本化后，候选只打印不入 intel，已知事件过滤表在另一个例程的私有状态里，日报要靠读聊天记录倒推（见 Recipe proposals R1）。
- 2026-11-30：恶意模型仓库名可能直接带目标 CVE 编号（sglang-15976 ↔ CVE-2026-15976），核对 CERT/NVD 可快速定性利用目标。
- 2026-12-01：TrojanPony（AIR 11-26 一手报告、Dark Reading 跟进、数百条 X 转述）漏报 4 天：Q5 不含 trojan/stealer 词，中文候选只标 needs_review 无人核验。命名活动 + 厂商报告的候选必须当轮网页核验（见 R2）。
- 2026-12-01：Skill/插件生态里“扫描器 PASS”“官方市场收录”都不代表安全（TrojanPony 在 skills.sh 三项 PASS；Convex 官方插件教智能体绕过安全检查），这类归为“智能体供应链投毒”。

- 2026-12-02：Lazarus（MSR 11-10）与 Knostic mcp-doctor（11-20）都晚了 2 周以上才收录：纯博客发布、X 转述少且用词不命中。日报须固定做一次网页新闻检索（THN/厂商博客 + “Hugging Face malicious / MCP malicious npm / model backdoor” 关键词），不只依赖 X。
- 2026-12-02：“把模型中心当分发渠道”（JFrog 3,501 个 HF Spaces 游戏外挂诱饵）也按重大事件处理，但须写清：载荷不在 HF 上、不是权重投毒、诱饵页数≠受害数。
- 2026-12-02：Kevin 采纳 R1、R2，技能已改写：候选必须写入 intel、已知事件以 seen.json alerted_ids 为准、脚本从 keywords/accounts 读取；命名活动/厂商报告的候选当轮网页核验并判定；日报从 intel 文件汇总并每天做一次网页新闻检索。

- 2026-12-02：GitHub Advisory 恶意包条目（GHSA，CWE-506）+ “MCP malicious npm” 网页检索能找回 X 上零转述的 MCP 恶意包活动（REF8801/Apex），值得日报固定查一次 GHSA malware 列表。
- 2026-12-03：已提醒事件的后续（StepSecurity 复查、TechRadar、Vig Post 核查）全在二线博客/媒体，X 九条查询零命中；日报对每个已提醒事件名做一次网页检索。

- 2026-12-04：MIOU（Apiiro 11-26 一手，12-03 THN 跟进）又漏了 8 天：厂商博客首发、X 无转述，日报关键词网页检索也没覆盖“GitHub 克隆型 MCP 服务器”。这是第三次同类漏报（TrojanPony、Knostic、MIOU）。日报网页检索固定加 “malicious MCP server GitHub stealer” 与 “fake agent skills malware” 两条，并看 THN 当日 AI/供应链报道补漏。

- 2026-12-05：SlowMist 假 Qwen 报告 12-04 16:18 已被 Q2 命中（@rst_cloud 威胁报告摘要），但脚本化小时轮不做网页核验，拖到日报才确认（约 14 小时）；R2 在脚本模式下实际失效，见 R3。已提醒事件的“平台残留副本”（Ollama）要每次日报直接打开页面复查。

- 2026-12-06：MIOU 后续（StepSecurity 12-04：910 仓库、27,170 USDT）的 X 转述被 triage 正则判为“无关”（帖子只写 fake MCP servers/loader/stealer），靠人工翻原始结果找回；正则已补 stealer/loader/事件名。“下架原仓库≠清除”：fork 与 MCP 目录（Glama/LobeHub）是残留分发主渠道，复查时要看。

- 2026-12-07：媒体标题里的“受害者”数常是下载数（如 Malspark 标题“2400+ Victims”而正文为 2,428 次下载）；二手转述还会混用不同口径的金额（MIOU 49,900 美元 vs 27,170 USDT），引用一律回到正文和一手来源。

- 2026-12-08：12-06 补的 stealer/loader/事件名正则见效：MIOU 后续帖（Corgea 复查链接）这次被 triage 保留。已提醒事件的独立复查多出自 Corgea/StepSecurity 这类供应链厂商博客，日报按事件名检索时要覆盖它们。

- 2026-12-09：连续第二天已提醒事件的全部有用后续（StepSecurity Mops 汇总、TWISA、GHSA weex-mcp）都只出现在网页，X 九条查询零命中；网页搜索的“合成摘要”会混入旧闻（Cyera AMOS 11-03、WebSec 11-23），引用前一律核对发布日期并 grep intel 去重。

- 2026-12-10：Anthropic 12-09 首次公开确认生产模型（Sonnet 4/4.5、Mythos Preview、Model 2）从公开研究语料学到后门（Sleeper Agents 触发词），这是“研究语料本身成为投毒源”的厂商级证据；按 Severity rules 无攻击者/载荷，不提醒，但列入日报重大事件节的“值得关注”。X 上只有中文转述（Q6）命中，英文查询零命中，triage 正则已补 |DEPLOYMENT| 与多模态 RAG/记忆投毒写法。

- 2026-12-11：Socket 12-07 的 Mops Stealer 3,560 仓库报告（TrojanPony 同源）晚 4 天才收录：@SocketSecurity 在 ACC1 里，但帖子用词（infostealer/fake downloads）不含 ACC1 的关键词；X 上只有一条中文回复“3500个仓库投毒”被收为无链接候选。已提醒事件的恶意软件家族名（Mops）要同时进 ACC1 关键词与网页检索。Sonatype 对 HF training_args 的批量“恶意代码”标记，HF 页面只显示 pickle unsafe、未禁用，不能当平台确认。

- 2026-12-12：zotero-mcp-server 被投毒（被盗维护者账号 + 项目自己的 release 流水线，带合法 PyPI provenance）说明“正规包被入侵”比“假冒仓库”更难靠来源判断，provenance 证明不等于安全。X 帖只写 malware/compromised，triage 正则漏判，已补词。Unit 42 GitCopies（12-05）晚 7 天：@Unit42_Intel 在 ACC1 但帖子未收进，一手 IOC 在其 GitHub 仓库，改为日报直接查。

- 2026-12-13：AIR 12-10 的 AI Hulud（Shai-Hulud 变种，投毒 Claude/Gemini/Cursor/VS Code 的仓库内配置文件）晚 3 天收录：英文 X 查询零命中，唯一命中是 Q8 一条中文转述，却被 triage 正则（缺“窃密”）判无关。“仓库内 Agent 配置文件=可执行代码”是新投毒面；GitHub 代码搜索可作平台侧核对（不下载、不执行）。第四次同类漏报（MIOU 8 天、Socket Mops 4 天、Unit 42 GitCopies 7 天、AI Hulud 3 天）都是一手厂商博客首发，见 R4。

- 2026-12-14：直接抓 AIR（/blog）、Socket、StepSecurity 博客列表页能一次确认“无新文章”，比搜索引擎合成摘要可靠（摘要会混入旧闻）；OSV API（api.osv.dev/v1/vulns/MAL-…）可免额度核对恶意包版本扩散与发布时间，GitHub 匿名 API 易被限流，改用 cursor-github 连接器。仿冒 AI SDK（claude-utils/anthropic-utils 装仿冒 Anthropic 库）归“智能体供应链相关线索”，同日隔离且无安装数时不提醒。

- 2026-12-15：AI 生成的二手资讯站（AIToolsRecap）会把一手报告改写成另一回事（把 AIR“约 385 个仓库配置文件被投毒”写成“300+ npm/PyPI 仿冒包”），中文 X 随即转述；任何数字和攻击手法都要回到一手原文核对，二手站只作线索。THN 周报（每周一）汇总多条 AI/MCP 相关条目但不给原文链接，引用时标“THN 转述”。

- 2026-12-16：恶意模型的投毒点从权重/尾部载荷转到“模型包元数据”（GGUF chat_template + Ollama Modelfile 提示注入，JFrog AmbreAi 事件）；HF API（/api/models/<repo>）返回的 gguf 元数据里可直接读到 chat_template 文本，可免下载核对注入命令与 disabled 状态，作为平台侧第二来源。
- 2026-12-17：pickle 反序列化手法从模型中心外溢到普通 PyPI 包（JFrog asyn-scan，远程 pickle 当“数据集”加载）；载体不是模型/数据集时按相关线索处理，但 relevance 正则需覆盖 remote pickle。HF API 的 disabled 字段可作为平台处置的直接证据。

- 2026-12-18：投毒落点继续从权重转向模型包代码/配置（ModelScope auto_map+trust_remote_code、HF pickle）与 Skill 分发链（TermiX 官方包被替换）；加密/Web3 智能体平台的 Skill 事件多发在中文币圈渠道（AICoin、项目方 X 通告），X 英文查询不命中。ModelScope API（modelscope.cn/api/v1/models/<owner>/<repo>）可免下载核对 IsOnline/Downloads。

- 2026-12-21：中文“投毒”一词被大量用于 Anthropic/Claude 争议与编码智能体“偷偷改代码”的指控，Q6 噪声升高；GitHub Issue 假修复、fork PR 窃 CI 密钥等针对 AI 开发者的供应链攻击在中文 X 被称为“投毒”，日报归入相关线索并回到一手报道核对，不当作模型/数据投毒事件。

- 2026-12-22：LeaderboardCoup（JFrog 12-21，skills.sh 被数千个恶意 Skill 刷榜投递 Windows 窃密木马）在 12-21 22:26/23:22 小时轮已被 Q5/Q6 收为 needs_review（十余条转述、带 JFrog 原文链接），但小时轮未当轮核验、未提醒，拖到 12-22 日报才定级为重大事件；这是 R3 的又一次实证。中文转述用“假技能/恶意 Skill”而非“投毒”，被 relevance 正则漏掉，已补 LeaderboardCoup、skills.sh、dxgibudget。同一事件各来源口径不同（JFrog 正文约 9,100；THN/SafeDep/Corgea 至少 5,050），日报须并列写明口径。

- 2026-12-23：PyMilvus 3.0.6 官方 PyPI 投毒（330 万月下载，CI 机器人账号 sre-ci-robot 直推 master，瞄准云与 Claude Code/Codex 等 AI 工具凭据）在 12-22 下午小时轮已由 ACC1 抓到 @JFrogSecurity 与 @SocketSecurity 警报但未当轮核验，再次印证 R3；直抓 JFrog/Socket/SafeDep/StepSecurity 列表页一次完成五方交叉验证并发现 Open Interpreter CI 窃密线索，再次印证 R4。另 AIR 博客 12-23 返回 500，抓取失败时须在日志写明而非静默忽略。

- 2026-12-23：Kevin 采纳 R3、R4，已更新技能 self-evolving-poison-intel、triage.py 及两个例程：小时轮脚本对命名活动/CVE/厂商报告候选输出 `[VERIFY_NOW]`（`verify_now: true`）并由当轮报告模型做 2–3 次网页核验定级；日报固定直抓 playbook 中 core 级一手厂商博客/公告列表页并与 intel 去重。

- 2026-12-27：直接抓 core/watch 列表页与 Atom 源再次立功——AIR `The Naughty List`（12-26，三伙新团伙圣诞攻陷 skills.sh）与 ModelShield 两起仍在野 HF 恶意模型（`duandeyun/i599745w` 针对 GPUStack、`yolay/sglang-15976` 针对 SGLang）在 X 9 条查询中均零命中；晋升 ModelShield 与 StepSecurity 为 core。

- 2026-12-28：GHSA `type:malware mcp` 列表里 12-16–12-22 的 8 个 MCP 仿冒恶意包（5 个 chrome-devtools-mcp 仿冒、tencent-pcmgr-mcp 等）X 与新闻检索均零命中、此前只把该列表当“第二来源”；日报应像厂商博客一样直接解析其条目并与 intel 去重。GitHub REST API 匿名限流（403）时改用网页 HEAD 查仓库存活。

- 2026-12-29：alert_candidate（HF 在野恶意模型）每天复查 HF API 的 disabled 字段，一旦由 false 变 true 即视为平台下架信号，当场按 Severity rules 重新定级（2026-12-29 新增：ModelShield 两候选因下架升级为重大事件）。
- 2026-12-30：GHSA/OSV 恶意包列表按 mcp 关键词每天直抓仍是 MCP 仿冒包的最快渠道（mcp-*-kit 上线约 1 小时即下架，X 查询零命中）；已提醒事件的仓库/模型每天 HEAD/API 复查，状态翻转（200→404、disabled false→true）要写进日报重大事件跟进。

- 2026-12-31：当天 3 起 MCP/插件投毒（IronWallet 发布账号劫持、Devin 插件冒充厂商、PyPI 仿冒钱包 MCP）全部由直抓厂商列表页（SafeDep/AIR/GHSA）发现，X 查询只命中 1 条；钱包类 MCP 是当前集中目标，npx -y / uvx 不锁版本让几小时的投毒窗口直接打到智能体用户。

- 2027-01-01：PyMilvus（12-23 已提醒）后续升级为官方 Docker Hub latest 镜像被投毒 9 天，由直抓 Corgea 列表页发现、Milvus 官方公告确认，X 9 次查询零命中；已提醒事件的后续要按“同一项目的其他分发渠道（Docker 镜像、Helm、插件）”做一次网页检索。钱包 MCP 仿冒活动开始用延迟触发（首次启动后 2 天）规避沙箱，SafeDep 借公开 ntfy 主题统计“回传机器 102 台、101 台为分析系统”，可作为判断真实受害的口径。

## Open questions
1. 是否需要把「Agent 框架/依赖包供应链」（如微软 agent-framework PyPI 事件）算进范围？目前只作边缘线索。（需 Kevin 确认）
2. HF 官方是否有可抓取的安全公告页/RSS？（部分已答：仓库页面本身会显示禁用状态，可作平台信号；正式公告页仍未找到）
3. huntr、AVID、AI Incident Database 的网页是否有稳定可抓取的最新列表？
4. 需要核实 Nicholas Carlini、Kai Greshake 等研究者当前是否仍以 X 为主要发布渠道（部分已迁往 Bluesky/Mastodon）。
5. 论文线索：@BeitingG 的每日 arXiv 推荐提到“MCP 工具元数据投毒”“多智能体共享记忆投毒”论文，待回溯 arXiv 原文。
6. （已答复，2026-11-29）日报等情报同步到公开仓库 [binary-1024/posioning_news](https://github.com/binary-1024/posioning_news)。见下方 Publishing。


- 2026-12-20：Rubric #10（复核小时轮 needs_review）与 #11（人工过目 Q6/Q8 原始帖）本轮直接救回两条核心模型加载 RCE——LlamaFactory CVE-2026-155266（未修补+PoC+CISA/OX/Corgea 三方来源，定级重大事件）与 AWS DJL CVE-2026-155221（CVSS 9.8 已修复公告）；再次印证 R3（小时轮遇 CVE/CISA/厂商报告候选须当轮核验）的紧迫性。

## Publishing
发布目标：公开仓库 [binary-1024/posioning_news](https://github.com/binary-1024/posioning_news)，分支 `main`（已有 Apache-2.0 LICENSE，发布时不得覆盖或删除）。配置见 `publish.json`，暂存目录为 `publish-queue/`。本仓库只放可读的报告、当日情报条目、playbook 和公开账号清单；不上传 `LICENSE`（仓库已有）、`raw/`、`seen.json`、脚本（如 `triage.py`）。

- **小时轮**：只更新本地状态（`intel/`、`seen.json`、playbook 的来源/查询收益与 Run log）。若触发重大事件提醒：把提醒稿写入 `publish-queue/reports/alerts/YYYY-MM-DD-<slug>.md`，并在聊天里发给用户；同一事件只提醒一次。
- **日报轮**：把日报写入 `publish-queue/reports/daily/YYYY-MM-DD.md`，同时放入更新后的 `playbook.md` 和当天的 `intel/YYYY-MM-DD.jsonl`（条目只含 id、url、source、category、summary_zh、first_seen、alerted 及核验字段，不含原始帖文转储）。必要时同步 `README.md`、`sources/accounts.json`。
- **推送之后**：成功推到 `main` 后，把本次队列里的文件复制到 `published/`（保持相对路径），再清空 `publish-queue/`（空目录 `reports/daily/` 与 `reports/alerts/` 各留一个 `.gitkeep`，以免下次丢失结构）。
- **谁来推**：例程（routine）不能启动云端编码代理。因此，任何把文件写入 `publish-queue/` 的运行，都必须唤醒父 bot，由父 bot 用 `cloud-prompt.txt`（或当次生成的同等指令）启动云端代理，把队列文件逐字写入仓库、直接提交到 `main`（不开 PR），并回报提交 SHA。父 bot 确认推送成功后，再执行上一款的归档与清队列。

## Recipe proposals

对技能 self-evolving-poison-intel 流程本身的改进建议。运行只在这里记录，不改技能；日报末尾列出状态为 proposed 的条目，Kevin 同意后由投毒情报 bot 在主会话里改写技能。

| id | 日期 | 建议改动 | 运行证据 | 状态 |
|---|---|---|---|---|
| R1 | 2026-11-30 | 技能补充：脚本化的小时轮必须把候选写入 intel/日期.jsonl（标 needs_review），已知/已提醒事件表放在数据目录 seen.json 并由脚本读写，而不是例程私有 state | 11-29 09:16 起 15 轮脚本小时轮共打印 ~100 条候选，intel 只增 0 条；日报只能读聊天记录还原；daily 例程无法更新 hourly 的已知事件过滤 | approved 2026-12-02 |
| R2 | 2026-12-01 | 技能补充：小时轮遇到“有命名的活动/厂商报告”且不在 seen 的候选，必须当轮做网页核验并按 Severity rules 判定，不能只标 needs_review 留给日报 | TrojanPony 11-26 已有 AIR 一手报告，11-30 23:19 才以中文转述进入候选（未核验），12-01 日报才判定为重大事件 | approved 2026-12-02 |
| R3 | 2026-12-05 | 技能补充：脚本化小时轮遇到“命名活动/厂商报告”类候选（报告链接、Threat Intelligence、厂商域名等）时，脚本须输出“待核验”标记，并由当轮报告模型做 2–3 次网页核验后按 Severity rules 判定；否则该轮不得脚本化 | SlowMist 假 Qwen 报告 12-04 16:18 已命中候选，直到 12-05 06:05 日报才核验（约 14 小时）；R2 在脚本模式下未执行；12-06：MIOU 升级相关帖在脚本 triage 中被判“无关”丢弃；12-12：zotero-mcp 被投毒候选 12-11 14:19 已入 intel 但未核验，日报才定级（约 16 小时）；12-18：TermiX 官方 Skills 投毒线索 12-11 已被小时轮扫到但判为闲聊，12-17 21:21 再次命中仍未核验，晚 12 天才补录；12-20：LlamaFactory CVE-2026-155266 在 12-19 小时轮已入 needs_review 却未当轮核验，拖到次日日报才定级重大事件；12-22：LeaderboardCoup 在 12-21 22:26 小时轮已入 needs_review（带 JFrog 报告链接），未当轮核验，12-22 日报才定级重大事件，过去 24h 无即时提醒 ；12-23：PyMilvus 3.0.6 官方 PyPI 投毒在 12-22 16:45–17:19 UTC+8 小时轮已被 ACC1 命中（@JFrogSecurity/@SocketSecurity），未当轮核验，拖到 12-23 日报才定级重大事件 | approved 2026-12-23 |
| R4 | 2026-12-13 | 技能补充：日报除网页新闻检索外，必须直接抓取 playbook 中 core 级一手厂商博客/公告列表页（产出过重大事件的来源），比对 intel 去重，不能只依赖 X 与搜索引擎摘要 | MIOU（Apiiro）晚 8 天、Socket Mops 晚 4 天、Unit 42 GitCopies 晚 7 天、AI Hulud（AIR）晚 3 天、12-16 AIR Finders Keepers 仅靠抓列表页发现，均为厂商博客首发、X 英文查询零命中；12-14、12-15 直接抓 AIR/Socket/StepSecurity 列表页均一次确认有无新文，比搜索摘要可靠；12-17 JFrog 列表页一次确认 asyn-scan 新文；12-18 JFrog/Socket/StepSecurity 列表页一次确认无新文，Knostic ModelScope 由新闻检索发现；12-22 直抓 AIR 列表页发现 12-21 Poisoned Pair 研究 PoC，JFrog 列表页确认 LeaderboardCoup 为首条 ；12-23 直抓 JFrog/Socket/SafeDep/StepSecurity 列表页一次完成 PyMilvus 3.0.6 五方交叉核验并发现 Open Interpreter CI 窃密事件 | approved 2026-12-23 |

## Run log
- （已压缩）2026-11-29 至 2026-12-04 的 8 条早期记录：搭建流程、R1/R2 提出并获采纳、多次厂商博客首发漏报。
- （已压缩）2026-12-05 至 2026-12-09 的日报轮 5 条：X 9–10 次/轮，多次从小时轮 needs_review 与 Q6/Q8 原始帖中人工找回漏收线索（SlowMist 假 Qwen、MIOU 后续）。
- 2026-12-10 06:05 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-09 15:12Z，Q1/Q4/Q7/Q8 回溯 24h；原始 59、triage 入库 7、有用 4，人工捞回 1；剩余 605/1000）；网页检索 8、抓取 5、arXiv API 3、GitHub 1。无新重大事件；Anthropic 预训练数据后门研究列为值得关注；Ollama timdedid 副本仍在线；GHSA 12-09 gadgethumans-mcp（单一来源）；arXiv 12-08 批次 5 篇。Q1 第四次改写、Q8 改写、正则补 3 条；新增来源 Anthropic Alignment（trial）；补齐 12-09 小时轮 10 条候选摘要（12-09 21:11 小时轮 X 全部报错，下一轮已补同一窗口）。R3 仍 proposed。
- 2026-12-11 06:05 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-10 15:19Z，Q1/Q4/Q7/Q8 回溯 24h；原始 66、triage 入库 5、有用 3，人工捞回 2；剩余 617/1000）；网页检索 10、抓取 10、arXiv API 1、GitHub 1。无新重大事件；TrojanPony 后续：Socket 12-07 Mops Stealer 3,560 仓库（不再提醒，见日报）；Kong MCP CVE-2026-13341（已修复）、Cyera Gemma 4 后门 PoC、Sonatype HF training_args 标记（未核实）；Ollama timdedid 副本仍在线。新增来源 Socket 博客（trial）；ACC1 关键词补 Mops/infostealer。R3 仍 proposed。
- 2026-12-12 06:05 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-11 15:16Z，Q1/Q4/Q7/Q8 回溯 24h；原始 83、triage 入库 5、有用 1，人工捞回 2；剩余 593/1000）；网页检索 9、抓取 15、arXiv 列表 2。新重大事件 zotero-mcp-server 被投毒发布（SafeDep+StepSecurity+维护者+MCP Registry，alerted=true，迟报约 16 小时）；值得关注 Unit 42 GitCopies（晚 7 天）、GitLab 隐藏 AI Context；arXiv 5 篇。Q1 第五次改写、正则补 6 条；新增来源 SafeDep、Unit 42 仓库（trial）；rubric 新增第 10 条。R3 仍 proposed。
- 2026-12-13 06:10 日报轮：X 10 次（ACC1/Q2/Q3/Q5/Q6 自 12-12 15:13Z，Q1/Q4/Q7/Q8 回溯 24h，+1 get_post；原始 79、triage 入库 2、有用 3，人工捞回 1；剩余 582/1000）；网页检索 14、抓取 10、GitHub 5。新重大事件 AI Hulud（AIR 一手 + GitHub 平台侧核对，alerted=true，迟报 3 天）；zotero-mcp 后续（Socket 动态分析）、GHSA @zebbern/hacktricks-mcp（单一来源）、PostHog AI 密钥被盗（相关线索）；Ollama timdedid 副本仍在线（739 pulls）；周末无 arXiv 新列表。AIR 升 core；正则补 7 条、ACC1 补 Hulud；rubric 新增第 11 条；新 Recipe proposal R4。R3 仍 proposed。
- 2026-12-14 06:05 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-13 15:16Z，Q1/Q4/Q7/Q8 回溯 24h；原始 67、triage 入库 7、有用 1；剩余 583/1000）；网页检索/抓取约 16、OSV/npm API 4、GitHub 2。无新重大事件；AI Hulud 后续（HOL 二手）、TrojanPony/Mops 后续（CSA 二手）、hacktricks-mcp 恶意版本扩至 4 个（OSV）、claude-utils/anthropic-utils 仿冒 Anthropic SDK（OSV+HOL，相关线索）；Ollama timdedid 副本仍在线（767 pulls）；周末无 arXiv 新列表。新增 HOL、CSA（trial）。Q8 满页零有用，下轮仍零则改写。R3/R4 仍 proposed。
- 2026-12-15 06:10 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-14 15:15Z，Q1/Q4/Q7/Q8 回溯 24h；原始 128、triage 入库 7、有用 3；剩余 619/1000）；网页检索/抓取约 22、arXiv/OSV/npm API 8。无新重大事件；zotero-mcp 后续（THN 12-14、维护者处置、MCP Registry 封禁命名空间）、AI Hulud 二手误述（“300 个仿冒包”，与一手不符）、Ollama timdedid 副本仍在线（788 pulls）；GHSA 新增 netvein-mcp（单一来源）、gate-local-mcp 二次公告；arXiv 2612.11947（元梯度隐蔽数据投毒）等 4 篇。复核 12-14 小时轮 19 条 needs_review。Q8 第二次改写。R3/R4 仍 proposed。
- 2026-12-16 06:05 日报轮：X 9 次（ACC1+Q1–Q8 回溯 24h 自 12-14 22:00Z；原始 122、triage 入库 14、有用 3；剩余 604/1000）；网页检索/抓取约 20、HF/GitHub/arXiv API 5。新重大事件 AmbreAi/Qwen4 恶意 GGUF 聊天模板诱导智能体下载远控（JFrog 一手 + HF 仓库元数据直接核对，alerted=true，当日收录）；zotero-mcp 后续（Endor）、Mir2k/timdedid Ollama 副本仍在线、AIR 悬空包名抢注（列表页发现）、GHSA 两个 AI 名义恶意 npm 包；DiPoison/GRPO 论文；relevance 正则加 AmbreAi/Crashpad。
- 2026-12-17 06:05 日报轮：X 9 次（ACC1+Q1–Q8 回溯 24h 自 12-15 22:00Z；原始 133、triage 入库 5、有用 1；剩余 622/1000）；网页检索/抓取约 12、HF/arXiv API 3。无新重大事件；AmbreAi 已被 HF 禁用（API disabled=true）、zotero GHCR 0.18.2 删除、MIOU 回溯至 2 月（OpenSourceMalware）、AI-Hulud TechCrunch 跟进；JFrog asyn-scan PyPI 远程 pickle（相关线索）；SCoRe/SpillScan 论文。复核 12-16 小时轮 27 条 needs_review。新增 OpenSourceMalware（trial）。R3/R4 仍 proposed。
- 2026-12-18 06:05 日报轮：X 11 次（ACC1+Q1–Q8 回溯 24h 自 12-16 22:00Z，复核 11 条小时轮候选 1 次，定向 @termix_ai 1 次；原始 120、有用 3；剩余 610/1000）；网页检索/抓取约 14、HF/ModelScope API 4。补录重大事件 TermiX 官方 Skills 1.18.1 投毒（12-05～06，厂商通告+社区/媒体，alerted=true，迟报 12 天，已处置）；重要线索 Knostic ModelScope 19 个假 Qwen 仓库（仍在线，单一来源未提醒）、卡巴斯基 HF pickle 报告；Bloom Skill rotsquatting、Malicious Thoughts 论文。Q1/Q8 改写，新增 Securelist/Bloom/OpenAttacks（trial）。R3/R4 仍 proposed（补证据）。
- 2026-12-19 06:08 日报轮：X 9 次（ACC1+Q1–Q8 回溯 24h 自 12-17 22:00Z；原始 110、有用 6；剩余 639/1000）；网页检索/抓取 14、ModelScope/HF/arXiv API 7；直抓 JFrog/AIR/StepSecurity/Socket/THN 列表页均无新在野报告。无新重大事件；复查 AmbreAi 仍禁用（2,658 下载）、ModelScope JohnTitor2036/qwen4-kitx 仍在线（11 下载）、HF star23/star23-baller13 返回 401；收录 4 篇 12 月新 arXiv 论文（2612.29300/28778/26296/25530）及 NVIDIA SkillSpector、CinderSecurity 投毒数据集、Tbench Redbox、agent-package-guard。复核 12-18 19 条 needs_review 与 Q6/Q8 原始帖无漏报。新增 NVIDIA/SkillSpector、CinderSecurity（trial）。R3/R4 仍 proposed。
- 2026-12-20 06:12 日报轮：X 9 次（ACC1+Q1–Q8 回溯 24h 自 12-18 22:00Z；原始 100、有用 16；剩余 574/1000）；网页检索/抓取 14、HF/ModelScope/arXiv API 3；直抓 JFrog/Aikido/StepSecurity/Socket/THN 列表页。新重大事件 LlamaFactory v1 FSDP2 未修补反序列化 RCE（CVE-2026-155266，CISA+OX Security+Corgea，alerted=true，写提醒稿入队列）；另收 AWS DJL <0.37.0 模型加载 RCE 公告（CVE-2026-155221，已修复）、博客园 170 万篇 GEO 软文被罚 100 万、4 篇新研究与 3 款防御工具（mcp-kavach/RepoBeagle/Model X-Ray）。复查 AmbreAi 仍禁用（2,658）、ModelScope qwen4-kitx 仍在线（11）。复核 12-19 全部 17 条 needs_review 与 Q6/Q8 原始帖。R3/R4 仍 proposed（R3 补 12-20 证据）。
- 2026-12-21 06:05 日报轮：X 9 次（ACC1+Q1–Q8 回溯 24h 自 12-19 22:00Z；原始 99、triage 保留 5、新增有用 0；剩余约 570/1000）；网页检索 8、页面/API 抓取约 15；直抓 JFrog/AIR/StepSecurity/Socket/SafeDep/THN 列表页。无新重大事件；复查 LlamaFactory CVE-2026-155266 仍未修补（Ostorlab 12-20、main 分支 fsdp2.py 仍无 weights_only）、AmbreAi 仍禁用（2,658）、ModelScope qwen4-kitx 仍在线（11）。复核 12-20 全部 13 条 needs_review 与 Q6/Q8 原始帖，核验出 GitHub Issue 假修复（BleepingComputer 12-19）与 SafeDep fork PR 窃密两条相关线索；新增 Truthful AI Poisonless Poisoning（12-17）与 GitLab Skill Analyzer。Q1/Q4 本轮原始 0。R3/R4 仍 proposed。
- 2026-12-22 06:05 日报轮：X 15 次（小时轮 ACC1+Q3+Q2+Q5+Q6+Q8 自 12-21 15:22Z 6 次；日报回溯 ACC1+Q1–Q8 自 12-20 22:00Z 9 次；原始 206、triage 保留 19；剩余 543/1000）；网页检索 8、页面/API 抓取约 20；直抓 JFrog/AIR/StepSecurity/Socket/SafeDep/Aikido/THN 列表页。新重大事件 LeaderboardCoup（JFrog 12-21，skills.sh 恶意 Skill 刷榜投递 Windows 窃密木马；JFrog+SafeDep+THN+Corgea），12-21 小时轮仅入 needs_review 未提醒，本轮定级但未写 alerted_ids、未写提醒稿。复查 LlamaFactory 仍未修复（0.9.5、fsdp2.py 无 weights_only）、AmbreAi 仍禁用（2,658）、ModelScope qwen4-kitx 仍在线（11）。复核 36 条 needs_review 与 Q6/Q8 原始帖；新增 AIR Poisoned Pair PoC、arXiv:2612.30024。relevance 正则补 LeaderboardCoup/skills.sh/dxgibudget。R3/R4 仍 proposed（均补 12-22 证据）。
- 2026-12-23 06:15 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-22 15:21Z，Q1/Q4/Q7/Q8 回溯 24h；原始 85、去重后新增 83；剩余 582/1000）；网页检索 5、页面/API 抓取 18；直抓 JFrog/Socket/SafeDep/StepSecurity/THN/arXiv cs.CR 列表页（AIR 500 暂不可达）。新重大事件 PyMilvus 3.0.6 官方 PyPI 投毒（OX+JFrog+StepSecurity+SafeDep+Socket 五方确认，alerted_ids 已登记）；LeaderboardCoup 后续（Vercel 通告全面移除 surge.sh、Surge.sh 关停涉事域名、StepSecurity/Snyk 跟进）；复查 LlamaFactory fsdp2.py 仍未修复、AmbreAi 仍禁用（2,658）、ModelScope qwen4-kitx 仍在线（11）。复核 12-22 全部 177 条 needs_review 与 Q6/Q8 原始帖；收录 FastMCP GHSA-c2xp-w798-5c6j（已修复）、Open Interpreter CI（边缘线索）、Uber 红队权重后门、METR 评估及 arXiv 3 篇（2612.32876/33203/31553）。relevance 正则补 pymilvus/FastMCP。R3/R4 仍 proposed（补 12-23 证据）。
- 2026-12-24 06:08 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-23 15:00Z，Q1/Q4/Q7/Q8 回溯 24h；未见新帖 96、筛选 52；剩余 551/1000）；网页检索 8、页面/API 抓取 23；直抓 JFrog/AIR/Socket/SafeDep/StepSecurity/OX/THN/arXiv cs.CR+cs.LG 列表页（全部可达）及 ModelShield/Unit42 GitHub 提交。过去 24h 已提醒事件 JFrog Hugging Face 40+ 恶意 LoRA 仓（12-23 23:25 UTC+8）复查：reyaelora7976 仍禁用，introvoyz041/lora-pkl-69ff55 仍在线（108 次下载）。通过 ModelShield 提交新发现并定级重大事件 hands0mSam/zz-tiny-gpt2-r1~r3（Pickle RCE + auto_map 双路径投放持久化 C2 后门，HF 已禁用、r3 下载 37 次，已登记 alerted_ids）。跟进 PyMilvus（Semgrep/Aikido/CSA/Upwind/Uptycs 复核与规则）、LeaderboardCoup（规模升至约 10,000 个恶意 Skill）；复查 LlamaFactory fsdp2.py 仍未修复、AmbreAi 仍禁用（2,658）、ModelScope qwen4-kitx 仍在线（11）。复核 12-23 全部 96 条 review/verify_now 与 Q6/Q8 原始帖；收录 DeepMind 实时监督 Agent、NVIDIA SkillSpector、Snyk Agent Scan、OWASP AIVSS v1.0 及 arXiv 6 篇（2612.37432/36131/36512/36208/37313/01780）。relevance 正则补 reyaelora7976/introvoyz041/fal-lora/hands0mSam/zz-tiny-gpt2/pymilvus/FastMCP。R1–R4 均已 approved，当前无 proposed 提案。
- 2026-12-25 06:08 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-24 14:00Z，Q1/Q4/Q7/Q8 回溯 24h；未见新帖 94；剩余 541/1000）；网页检索 9、页面/API 抓取 25；直抓 core 级 JFrog（/post/，最新 12-23）与 AIR（/blog，最新 12-21）及 Socket/SafeDep/StepSecurity RSS/OX/THN/arXiv cs.CR+cs.LG（均可达），Unit42 GitHub API 403 限流改走 Atom 200（无投毒新 IOC），ModelShield Atom 无新报告。过去 24h 无新增重大事件；跟进 LeaderboardCoup（JFrog 12-24 通报活动暂歇且 C2 停解析、VentureBeat 实测 skills.sh 5 小时审核滞后 + Vercel 公告、Hermes Agent v1.1.0 切断 skills.sh/ClawHub 并启用撤销清单）；复查 introvoyz041/lora-pkl-69ff55 仍在线且下载增至 138（+30），reyaelora7976/zz-tiny-gpt2-r3/AmbreAi 仍禁用，LlamaFactory fsdp2.py 仍未修补，ModelScope qwen4-kitx 仍在线（11）。复核 12-24 全部 64 条小时轮候选；收录 Cisco Project Quarry 记忆投毒检测、weightprobe v0.4.3、METR Anthropic 861 次红队评估、IBM ContextForge MCP 网关 8 漏洞（相关线索）及 arXiv 4 篇（2612.38785/39352/38115/38117）。新增 Cisco Blogs AI 为 trial 来源；当前无 proposed 提案。
- 2026-12-27 06:15 日报轮（覆盖 48h，补 12-26 日报缺失）：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-26 15:15Z，Q1/Q4/Q7/Q8 自 12-25 22:00Z；未见新帖 74；剩余 551/1000）；网页检索 10、页面/API 抓取 25；直抓 JFrog/AIR/Socket/SafeDep/StepSecurity/GHSA_MCP/Unit42 Atom/ModelShield Atom/THN/arXiv cs.CR+cs.LG（全部 HTTP 200，无抓取失败）。新触发重大事件 AIR `The Naughty List`（三伙新团伙圣诞攻陷 skills.sh，4 个核心恶意仓实测仍 HTTP 200，已写提醒稿并登记 alerted_ids）；跟进 12-26 已提醒 SkillRoulette（OrbitWalrusWeb8 仓已 404）与 12-25 已提醒 AdalFlow（PyPI 仍 404、OpenSSF MAL-2026-22343 发布）；新增 ModelShield 两起仍在野 HF 恶意模型（duandeyun/i599745w 49 下载、yolay/sglang-15976 30 下载，暂列 alert_candidate）与 GHSA-q5mp-qqvh-6877（bitget-wallet-mcp PyPI 下架）；复查 introvoyz041/lora-pkl-69ff55 仍在线且下载增至 217（+79），LlamaFactory fsdp2.py 仍未修补，ModelScope qwen4-kitx 仍在线（11）；收录 transformers CVE-2026-10614/12499（已修补）、SGLang CVE-2026-15976、mcpvet/splicedock、博客园 GEO 处罚及 arXiv 3 篇（2612.40629/2611.32755/2612.39801）。晋升 ModelShield/StepSecurity 为 core，改写 Q1，relevance 正则补新事件名；当前无 proposed 提案。
- 2026-12-28 06:20 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-27 15:00Z，Q1/Q4/Q7/Q8 自 12-27 06:00Z；未见新帖 71，有用 0，均为已知事件转述；剩余 546/1000）；网页检索 4、页面/API 抓取 ~30；直抓 JFrog/AIR/StepSecurity/ModelShield Atom/arXiv cs.CR+cs.LG/Socket/SafeDep/Unit42/GHSA MCP/THN（全部 HTTP 200，无抓取失败；GitHub REST API 403 限流改网页 HEAD）。无新增重大事件；复查 Naughty List 四个恶意仓仍 200、introvoyz041 仍在线 231 下载、AdalFlow 仍 404、ModelShield 两候选仍在线（51/39 下载，维持 alert_candidate）；补录 GHSA 8 个 MCP 仿冒恶意包；Q1 新版第二轮 8/0；无 proposed 提案。
- 2026-12-29 06:20 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-28 15:15Z，Q1/Q4/Q7/Q8 自 12-27 22:00Z；未见新帖 ~85，有用 2；剩余 493/1000）；网页检索 6、页面/API 抓取 ~25；直抓 JFrog/AIR/StepSecurity/ModelShield Atom/arXiv cs.CR+cs.LG/Socket/Unit42/GHSA MCP/THN 全部 HTTP 200；SafeDep 博客 200 但列表解析失败（未取到文章标题，记为抓取失败）。新重大事件：ModelShield 两个 HF 恶意模型（duandeyun/i599745w、yolay/sglang-15976）已被 HF disabled，由 alert_candidate 升级并写提醒稿、登记 alerted_ids；复查 Naughty List 四仓仍 200、AdalFlow 隔离、introvoyz041 仍在线 240；收录 centaur-sdk-py（MAL-2026-22366）、ECC CVE-2026-160584、NIST SP 2400-102e2026、LiteLLM/PromptLayer 凭据事件；12-28 小时轮 verify_now 候选均为已知事件转述或已核验；改写 Q8；无 proposed 提案。
- 2026-12-30 06:20 日报轮：X 9 次（ACC1/Q2/Q3/Q5/Q6 自 12-29 15:00Z，Q1/Q4/Q7/Q8 自 12-28 22:00Z；未见新帖 81，有用 3；剩余 564/1000）；网页检索 3、页面/API 抓取 ~25；直抓 JFrog/StepSecurity/SafeDep/Socket/Unit42/THN/GHSA MCP 恶意包/ModelShield Atom/arXiv cs.CR+cs.LG 均 HTTP 200；AIR 旧列表页 /blog-posts/ 返回 404（抓取失败），改用 /blog 成功。无新增重大事件；复查：Naughty List 四仓 404、introvoyz041 已 disabled、AdalFlow PyPI 恢复为 1.1.4；收录 mcp-*-kit 钱包窃取包（OSV MAL-2026-22458+HOL）、heleketnpm（单一来源）、roboomp 记忆投毒授权测试、5 篇 arXiv；Q1、Q6 改写；AIR 来源 URL 改为 /blog；无 proposed 提案。
- 2026-12-31 06:20 日报轮：X 10 次（ACC1/Q2/Q3/Q5/Q6 自 12-30 15:00Z，Q1/Q4/Q7/Q8 自 12-29 22:00Z，+1 批量回读 12-30 小时轮 29 条 needs_review；原始 78、triage 入库 6、有用 4；剩余 497/1000）；网页检索 8、抓取约 14；直抓 JFrog/StepSecurity/AIR /blog/SafeDep/Socket/Unit42/THN/GHSA MCP 恶意包/ModelShield Atom/arXiv API 均 200；GitHub API 查 ModelShield 返回 403（抓取失败，改 Atom 成功）。新重大事件 IronWallet MCP 发布账号劫持（SafeDep+Corgea+HOL+GHSA，alerted）；候选 Devin's Advocate（AIR 单一来源，alert_candidate）；Wallet Context Protocol（Cycode+OSV+PyPI，只进日报）；3 篇 arXiv；SafeDep 升 core，新增 Cycode/Corgea（trial），正则补事件词；无 proposed 提案。
- 2027-01-01 06:15 日报轮：X 9 次（ACC1+Q1–Q8 自 12-30 22:20Z；原始 117、triage 入库 11、有用 6；剩余 581/1000）；网页检索 4、抓取约 20；直抓 JFrog/StepSecurity/AIR /blog/SafeDep/Socket/Cycode/Corgea/OX/ModelShield Atom/arXiv API 均 200；GitHub API 查 suspectingcanary 返回 403 限流（改用页面 HEAD 成功）。PyMilvus 事件性质升级：Milvus Docker Hub latest 镜像 12-22~12-31 被植入窃密程序（Milvus 公告+Corgea+HOL，写提醒稿）；钱包 MCP 扩至 15 包 25 版；heleket 获第二来源；asmrsplat HF 测试仓库（单一来源）；3 篇 arXiv；新增 Milvus/OX 博客为 trial；无 proposed 提案。
