# 重大事件提醒 · 2026-11-29 · Hugging Face 恶意 GGUF 模型（Mir2k / timdedid）

- **概述**：Malspark 发现 HF 上 2 个账号（Mir2k、timdedid）的 5 个恶意 GGUF 模型。Mir2k 在张量之后藏了 Windows 远控木马“ollie”，并改写 chat template，诱导用户执行解包用的 PowerShell；timdedid 通过模板劫持智能体工具调用。[Malspark](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- **受影响**：Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF、Mir2k/Inkling-2-Mini-Uncensored-GGUF、timdedid/qwen3.8-cyber-uncensored、timdedid/qwen3-cyber-UNCENSORED-2、timdedid/qwen3-cyber-UNCENSORED；Ollama 上还有 timdedid/qwen3-1.7b-cyber。
- **利用状态**：截至 11-27 下载 2,428 次（Malspark），11-28 为 2,807 次（i10X）；下载次数不是受害人数。HF 已禁用全部 5 个仓库（[HF 页面](https://huggingface.co/Mir2k/Huihui-Qwen3.5-9B-abliterated-GGUF)、[第三方公告页](https://pranava0x0.github.io/vibe-coding-security/advisories/2026-11-hugging-face-gguf-repositories-mir2k-timdedid-remove-and-rotate.html)）；i10X 称 Ollama 副本仍在线（未核实）（[i10X](https://i10x.ai/news/hugging-face-gguf-malware-mir2k-timdedid-ollama-copy-still-live)）。
- **处置**：删除上述模型文件；跑过的机器轮换浏览器保存的密码和钱包凭据；运行本地 GGUF 前检查 tokenizer.chat_template。
- 受害人数：未知。
