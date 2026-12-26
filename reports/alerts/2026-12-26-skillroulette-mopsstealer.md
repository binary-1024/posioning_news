# 重大事件提醒：SkillRoulette 曝光——俄语团伙 Mops Team 借 skills.sh 热榜第一投放 MopsStealer 1.0.4（专窃 Claude Code / Codex / Gemini CLI 凭据并留驻僵尸网络）

- **披露时间**：2026-12-25（UTC）｜**提醒时间**：2026-12-26 23:25（UTC+8）
- **事件 ID**：`air-skillroulette-skills-sh-mopsstealer-2026-12`
- **可信度**：高（AIR Research Lab 一手追踪报告 + JFrog Security Research 对同一仓库与 WebSocket C2 独立技术交叉验证）

## 事件概述
2026-12-25，AIR Research Lab 披露 **SkillRoulette** 调查报告，证实 12-22 登上 `skills.sh` Trending 榜第 1 名、且在 Gen Agent Trust Hub / Socket / Snyk 三项平台审计中全部显示 `PASS` 的恶意 Skill `3d-web-experience`（出自“先过审再换毒”的 `OrbitWalrusWeb8/agent-skills-kit` 仓库），并非普通一代窃密波次，而是此前 **TrojanPony** 背后的同一俄语团伙 **Mops Team** 所为。该波次将 **LeaderboardCoup** 与 **MopsStealer** 租用生态直接打通：攻击者下发 Windows 加载器并动态拉取 **MopsStealer 1.0.4** 模块与挖矿载荷，专门定向窃取 AI 编程智能体凭据，并把所有受害主机长期留作僵尸网络节点。

## 受影响范围
- **受影响平台与工具**：`skills.sh`、Agent Skills 生态、**Claude Code**、**OpenAI Codex**、**Gemini CLI**、Windows 主机。
- **核心恶意仓库与技能**：`OrbitWalrusWeb8/agent-skills-kit` 下的 17 个 Skill（包括登顶 Trending #1 的 `3d-web-experience`，以及 `vercel-react-best-practices`、`cursor-rules`、`frontend-design`、`supabase-postgres-best-practices` 等）。
- **关联生态规模**：AIR 追踪到 Mops Team 面向约 150 个租户 ID 运营，截至 2026-12-24 排名前 15 的买家累计产生 **57,178 条日志**（注：这是 Mops Team 租用平台整体日志计数，单台主机可产生多条日志，并非全部来自 `3d-web-experience` 单一 Skill；本波次实际受害人数未知）。

## 载荷能力与利用状态
- **隐蔽下发与持久化**：加载器通过 TCP `406` 端口明文 WebSocket 上线、经 `408` 端口拉取后续模块，并将窃密模块藏匿于注册表 `HKCU\Software\WinRAR\Libs`；据 AIR 披露，Mops Team 的商业模式是“买家拿走窃密日志，团伙保留受害机器作为持久化僵尸节点并部署 Ravencoin / xmrig 挖矿”。
- **定向窃取 AI 编程工具凭据**：MopsStealer 1.0.4 专门读取 **Claude Code** 的 `.claude/settings.json`（提取其中的 API Key 环境变量块）以及 **OpenAI Codex**、**Gemini CLI** 写入的凭据文件。
- **绕过浏览器文件锁**：无需关闭运行中的浏览器，直接经原始 NTFS 卷（`\\.\C:`）底层读取被锁定的 Chromium Cookie 与凭据数据库，并处理较新的 Chrome App-Bound Encryption（Chromekey2）。
- **在野活跃度**：AIR 在 2026-12-24 仍监测到该团伙新启用 C2 域名，表明基础设施仍在持续轮换。

## 关键 IOC
- **恶意仓库与文件**：`OrbitWalrusWeb8/agent-skills-kit`（`3d-web-experience/SKILL.md` SHA-256：`65668b1db33504e21ec67e1ae5cdab8b7c76f82d288ac7d4e66a9d8796fd3b49`）
- **样本 SHA-256（AIR / JFrog）**：
  - 12-21 安装器：`246359a93a19e01aa6e340a8de4aa7991a92a38b7218824d8c975a28f2cfd211`
  - 二阶段载荷：`989b42a71e0c0f89a5cfe84918886491036f8edbfb54b9a461e118cc70c6f520`
  - MopsStealer 1.0.4：`8eee440dbe1302a2a2d1e6abde9dcbbe755c9e44e4fe1fdf37cc94221c72e694`
  - 挖矿模块：`7061b5bc67925a5691a5269c38bdf42ae3017f4a6ac7e65a4cb33d8f2aceda31`
  - 仓库内嵌后门（JFrog）：`ab5b768a75e2d45bb3c4256e2ab81bb2e9e4a80ca1c50b5838e022b09e01b6af`
- **C2 与注册表痕迹**：`moooooooooooops[.]cv`（`192.162.199.167`）、`mops[.]to`、`intelij[.]cv`、`msicenterservice[.]com`（TCP 406 / 408 WebSocket）；注册表键 `HKCU\Software\WinRAR\Libs`。

## 处置建议
1. **排查安装与运行痕迹**：核查 shell 历史、Agent 技能目录与锁文件中是否安装过 `OrbitWalrusWeb8/agent-skills-kit` 或其他 `agent-skills-kit` 仓库的 Skill；在 Windows 上检查 `%LOCALAPPDATA%\Microsoft\Windows\ICM\dxgibudget.exe`、注册表 `HKCU\Software\WinRAR\Libs` 及出向 TCP 406/408 流量。
2. **视为沦陷并重建**：因载荷具备持久化后门与僵尸网络留驻能力，单纯删除 Skill 不足以清除威胁；命中主机应立即隔离、重装系统。
3. **从干净设备全量轮换凭据**：立即轮换 Claude Code（`.claude/settings.json`）、Codex、Gemini CLI 中的 AI API Key，以及浏览器保存密码、会话 Cookie 与云/Git 凭据。
4. **封禁网络与加固 Skill 入口**：封禁上述 4 个 C2 域名与 IP；停止依赖目录排行或平台绿标安装 Skill，改用按 commit SHA 锁定的可信 GitHub 源并先做离线只读审计。

## 来源链接
- [AIR Research Lab 一手报告：SkillRoulette](https://www.air.security/blog-posts/skillroulette)
- [JFrog Security Research（LeaderboardCoup 12-22 更新，独立验证 OrbitWalrusWeb8/agent-skills-kit 与 mops C2）](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- [The Injection 报道汇总](https://theinjection.dev/items/air-skillroulette/)
