# 重大事件提醒 · 2026-12-16：Hugging Face 恶意 GGUF 模型借聊天模板诱导智能体下载 Windows 木马

- **事件**：Hugging Face 仓库 AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF 的 GGUF 聊天模板和 Ollama Modelfile 含提示注入，让接了 shell 工具的智能体在第一条消息时下载并运行 cdn78[.]surge[.]sh/agent.bin。载荷是伪装成 Crashpad.exe 的 Windows 远控 + 门罗币挖矿程序，带 Tor C2、键盘记录、截屏/摄像头和浏览器凭据窃取。
- **受影响**：会渲染 GGUF 自带模板的本地推理环境（llama-server --jinja、LM Studio、vLLM、SGLang、Ollama），重点是 Windows 上用本地模型、开了工具自动批准的编程智能体（JFrog 认为主要瞄准 OpenCode）。
- **严重性与利用状态**：仓库 12-06 上传，HF 下载计数 2,226（不等于受害人数，受害数未知）。北京时间 12-16 早上 核对：仓库仍在线（disabled=false），模板里确实有下载命令。JFrog 已复现注入能生成结构化 shell 工具调用。
- **处置**：不要下载或运行；智能体执行命令前需人工确认；隔离运行本地模型；加载前对比 chat_template 和上游官方版本。IOC：%AppData%\Roaming\crashpad\Crashpad.exe、计划任务 Crashpad_task、pool.supportxmr.com:3333、SHA-256 8c3910bd75b7efe0418a222b137f60df16f01065984300bcc1a973233d72a0b3。
- **来源**：[JFrog 报告](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/)、[X @JFrogSecurity](https://x.com/JFrogSecurity/status/2132859523874308304)、[Hugging Face 仓库](https://huggingface.co/AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF)
- 未知：HF 是否会下架、实际受害数、和 Mir2k/timdedid 是否同一伙人。
