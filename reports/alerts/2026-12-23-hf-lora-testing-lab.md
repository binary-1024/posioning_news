# 重大事件提醒：Hugging Face 40+ 恶意 LoRA 仓库针对 AI 模型摄取基础设施发起 Pickle RCE 与 SSRF 探测

- **披露时间**：2026-12-23（UTC）｜**提醒时间**：2026-12-23 23:25（UTC+8）
- **事件 ID**：`jfrog-hf-lora-testing-lab-2026-12`
- **可信度**：高（JFrog Security Research 一手研究报告 + Hugging Face Hub API 独立实测交叉验证）

## 事件概述
JFrog Security Research 于 2026-12-23 披露了一起利用 Hugging Face 仓库针对 AI 模型摄取与推理后端（多项命名与指标指向 `fal.ai`）的系统化攻击测试活动。攻击者于 2026-12-20 通过两个关联账号——新注册账号 `reyaelora7976`（40 个系统命名模型仓库 + 1 个静态 Space `brandkit-site`）与拥有三年正常发布史的老账号 `introvoyz041`（自 2023-07-30 起发布数百个模型与上千数据集）——批量上传伪装成 PyTorch/SafeTensors 的恶意 Python Pickle 载荷、畸形 SafeTensors 文件、TOCTOU 文件替换实验与浏览器端 SSRF 探测脚本，共享同一 `webhook.site` 回传通道与相同 Model Card。

## 受影响平台与关键实体
- **平台**：Hugging Face Hub（模型仓库与 Spaces）；疑似定向目标为下载并处理 Hugging Face LoRA 模型的后端摄取基础设施（指标指向 `fal.ai`）。
- **关联账号**：`reyaelora7976`、`introvoyz041`
- **代表仓库与 Space**：`reyaelora7976/fal-lora-46089`、`reyaelora7976/brandkit-site`、`introvoyz041/lora-pkl-69ff55`，以及 `fal-lora-*`、`fal-ssrf-*`、`sqli-*`、`toctou_swap*`、`pkl_exec`、`pkl_ossystem`、`torchzip_exec` 等 40 余个仓库。

## 严重性与利用状态
- **载荷能力**：4 类恶意 Pickle 载荷可在反序列化时窃取进程环境变量（云凭据、API Key、数据库连接串、Hugging Face Token）、探测本地端口与 AWS/GCP/ECS 云元数据端点（`169.254.169.254`、`169.254.170.2`、`metadata.google.internal` 及 `sslip.io` 绕过域名）并外传至 `webhook[.]site/1d80393e-dfc8-4e64-8d81-51b5a808cc32`；Space 内 `js1.html`–`js4.html` 另含浏览器端内网与元数据探测脚本。
- **平台下架与下载现状（2026-12-23 23:25 UTC+8 实测）**：
  - `reyaelora7976/fal-lora-46089` 与 `reyaelora7976/brandkit-site` 已被 Hugging Face 禁用（`disabled: true`）。
  - **`introvoyz041/lora-pkl-69ff55` 目前仍在线（`disabled: false`），Hugging Face API 显示下载量 108 次**（下载数不等于确认受害人数）。
- **在野受害情况**：未知（JFrog 明确表示无法确认疑似目标是否已被成功攻破）。

## 处置建议
1. **立即排查与封禁**：排查模型加载日志、镜像与缓存中是否拉取过 `reyaelora7976` 或 `introvoyz041` 下上述可疑仓库（尤其 `introvoyz041/lora-pkl-69ff55`）；在出网策略中封禁并排查流向 `webhook.site/1d80393e-dfc8-4e64-8d81-51b5a808cc32` 及 `169.254.169.254.sslip.io`、`0affff01.sslip.io` 的流量。
2. **加固模型摄取管线**：仅允许加载经校验的 SafeTensors 并禁止回退到 Pickle；PyTorch 升级至 ≥ 2.6 且强制 `weights_only=True`；按 commit SHA 锁定外部模型版本以防 TOCTOU 文件替换。
3. **隔离元数据与凭据**：模型推理/摄取容器默认禁用出网或启用白名单，封堵云元数据端点（启用 IMDSv2 并限制跳数），避免在模型加载进程环境变量中挂载高权限云凭据与 HF 写令牌；若曾加载上述仓库请立即轮换凭据。

## 来源链接
- [JFrog Security Research 一手报告](https://research.jfrog.com/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/)
- [JFrog Security X 官方披露](https://x.com/JFrogSecurity/status/2135752718417355064)
- [Hugging Face API：`reyaelora7976/fal-lora-46089`（已禁用）](https://huggingface.co/api/models/reyaelora7976/fal-lora-46089)
- [Hugging Face API：`introvoyz041/lora-pkl-69ff55`（仍在线，108 次下载）](https://huggingface.co/api/models/introvoyz041/lora-pkl-69ff55)
