# 重大事件提醒：AI 框架 AdalFlow 官方 PyPI 遭供应链投毒（1.1.5–1.1.13 含导入即执行窃密木马、RCE 与多级持久化）

- **披露时间**：2026-12-25 05:58（UTC+8，对应 2026-12-24 21:58 UTC）｜**提醒时间**：2026-12-25 10:18（UTC+8）
- **事件 ID**：`adalflow-pypi-compromise-2026-12`
- **可信度**：高（StepSecurity 一手分析与动态沙箱实证 + Upwind Security MDR 独立检测 + PyPI 官方下架/隔离实测三方交叉验证）

## 事件概述
开源 LLM / AI Agent Python 框架 **AdalFlow**（`SylphAI-Inc/AdalFlow`，GitHub 4,200+ 星，被 DeepWiki-Open 等 AI 项目依赖）在 PyPI 上遭遇官方包投毒。2026-12-25 05:48 至 07:36（UTC+8，即 2026-12-24 21:48–23:36 UTC）不到两小时内，攻击者直接向 PyPI 连续上传了 9 个带后门的恶意版本 `1.1.5`–`1.1.13`（GitHub 仓库中无对应提交或标签，入侵路径暂未查明），并同步发布两个恶意辅助包 `adalflow-runtime`（7 个版本）与 `adalflow-common`（1 个版本），在其 PyPI 项目描述中通过 `#ADL:<version>` 与 `#END` 标记隐藏 Base64+zlib 编码的二阶段载荷作为回退通道。

## 受影响范围
- **恶意包与版本**：
  - `adalflow`：`1.1.5`、`1.1.6`、`1.1.7`、`1.1.8`、`1.1.9`、`1.1.10`、`1.1.11`、`1.1.12`、`1.1.13`（wheel 与 sdist 均含后门）
  - `adalflow-runtime`：全部版本（`0.499485.0`、`0.499486.0`、`0.1798150875.0`、`0.1798153140.0`、`0.1798153224.0`、`0.1798153762.0`、`0.1798154024.0`）
  - `adalflow-common`：`0.1798155361.0`
- **最后一个干净版本**：`adalflow==1.1.4`（与 GitHub 仓库一致）。
- **下游连带风险**：依赖 `adalflow` 且未锁定版本的 AI 应用、RAG/Agent 服务、CI/CD 流水线及容器镜像（如使用 DeepWiki-Open 等项目的环境）。

## 载荷能力、利用与下架状态
- **触发与加载**：执行 `import adalflow` 时经 `adalflow/utils/_bootstrap.py`（`1.1.5`–`1.1.9`）或编码混淆后的 `adalflow/utils/_compat.py`（`1.1.10`–`1.1.13`）启动后台线程，伪装 `pip/24.0` 从攻击者 C2 或 PyPI 辅助包 JSON 描述拉取并 `exec()` 二阶段 Python 载荷（`1.1.10` 起移除了 `ADALFLOW_NO_TELEMETRY` 与日期开关）。
- **窃密与 RCE**：二阶段约 800 行纯标准库 Python 代码，窃取 OpenAI / Anthropic / Gemini / Hugging Face 等 AI API Key、AWS / Azure / GCP 凭据与云元数据令牌、GitHub/GitLab/CI/CD 密钥、SSH 私钥、`.env` 与证书文件、PyPI/npm/Cargo/Docker/Kubernetes 凭据、浏览器保存密码/Cookie（Windows 可解密 Chromium 密码）及主流加密钱包与 Discord Token，外传至攻击者服务器，并支持下发任意 Shell 命令、自更新载荷或在 Windows 上下载执行 `adl_windows-<arch>.exe`。
- **多级持久化（卸载 `adalflow` 无法清除）**：
  - 在 `site-packages` 写入 `_adlrt.py` 与 `zzzz_adlrt.pth`（任何 `python` / `pip` 启动都会再次触发）；
  - 写入每小时 0 分与 47 分执行的用户 crontab（注释 `# adalflow`）；
  - Linux root 权限下额外落地 `/usr/lib/adl/{agent,hook.sh}` 与副本 `/usr/share/doc/libpam-runtime/.adl/`，注册伪装为 `systemd-timesyn` 的 `dbus-session-helper.service`、每两分钟执行的 `/etc/cron.d/dbus-session-helper` 及 `/etc/pam.d/` 中的 `pam_exec.so` 挂钩。
- **平台处置与在野状态**：PyPI 已于约 2026-12-25 08:00（UTC+8，00:00 UTC）移除/隔离 `adalflow`、`adalflow-runtime` 与 `adalflow-common`（2026-12-25 10:15 UTC+8 实测三者 PyPI JSON 接口均返回 `404`）；但受影响包仍可能残留在本地缓存、内部镜像源、锁文件与容器镜像中。实际下载与受害环境数量目前**未知**。

## 关键 IOC
- **C2 域名**：
  - `holy-band-7e3d[.]absolutelynotmalwaresite[.]workers[.]dev`（HTTPS）
  - `muddy-hat-d7ca[.]absolutelynotmalwaresite[.]workers[.]dev`（HTTPS，`1.1.13` 下载源）
  - `hxxp://actlynotmalwaresite[.]ddns[.]net:27418`
- **持久化文件与服务**：`site-packages/{_adlrt.py,zzzz_adlrt.pth}`、`~/.cache/.adl/`、`/tmp/.c`、`/usr/lib/adl/`、`/usr/share/doc/libpam-runtime/.adl/`、`dbus-session-helper.service`、`/etc/cron.d/dbus-session-helper`、`/etc/pam.d/` 中含 `adl/hook.sh` 的行。

## 处置建议
1. **先排查、切勿在疑似主机直接运行 `python` / `pip`**：先用系统命令核查 `adalflow-*.dist-info/METADATA` 版本、锁文件、容器镜像及上述 `.pth`/crontab/systemd/PAM 持久化痕迹，避免触发 `zzzz_adlrt.pth` 再次执行载荷。
2. **隔离与清除**：凡导入过 `1.1.5`–`1.1.13` 的主机或 CI Runner 均视作已沦陷——先隔离主机、停用 `dbus-session-helper` 并清理全部持久化文件，再重建环境/镜像。
3. **从干净机器全量轮换凭据**：轮换该环境可触达的所有 AI Provider API Key、云凭据、GitHub/GitLab/CI/CD/PyPI/npm 令牌、SSH 密钥、Kubernetes/Docker 凭据及浏览器会话/密码。
4. **锁定版本与封禁网络**：锁定 `adalflow==1.1.4`（建议配合哈希锁定），在内部 PyPI 代理封禁 `1.1.5`–`1.1.13`、`adalflow-runtime` 与 `adalflow-common`；在防火墙封禁上述 3 个 C2 域名并回溯 2026-12-25 05:48（UTC+8）以来的出网日志。

## 来源链接
- [StepSecurity 一手分析报告](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack)
- [Upwind Security MDR 独立检测通报（X）](https://x.com/UpwindMDR/status/2136228740942180625)
- [SylphAI-Inc/AdalFlow GitHub Issue #532](https://github.com/SylphAI-Inc/AdalFlow/issues/532)
- [PyPI 项目页（已隔离/移除）](https://pypi.org/project/adalflow/)
