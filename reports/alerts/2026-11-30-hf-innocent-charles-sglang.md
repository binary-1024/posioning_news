# 重大事件提醒 · 2026-11-30：Hugging Face innocent-charles `sglang-*` 恶意模型投放 Sliver C2

- **概述**：HF 账号 `innocent-charles` 上传了一批 `sglang-*` 模型。其 `pytorch_model.bin` 在 `torch.load` 时通过 pickle 执行代码；部分模型下载 Sliver C2 植入程序（`hf-cache.com/.sx1.gz`），并写入 `zz-sup.pth` 启动钩子实现持久化。ModelShield 的扫描虚拟机因此被控制约 30 小时。
- **受影响**：任何用 `torch.load` 加载过这些模型的环境（transformers、pipeline、SGLang 服务器等）。只下载、不加载不会执行载荷。仓库名中的“15976”与 SGLang CVE-2026-15976 一致；“针对 SGLang 的利用”是推断。
- **严重性与利用状态**：在野真实载荷，有确认受害主机。下架前每个仓库约有 16–25 次下载（下载数≠受害人数）。HF 于 11-29 03:40（UTC+8）禁用了被报告的仓库。
- **IOC**：`hf-cache.com`、`dl.hf-cache.com`、`*.oast.me` 回连、`/tmp/.nk/x`、`/tmp/.nk/sup.sh`、`/var/tmp/.s_x`、`zz-sup.pth`、`/tmp/sg15976_*`。
- **处置**：先别启动 python3，用 shell 检查上述文件，并封锁上述域名；SGLang 用户升级到已修复版本，避免加载不可信的 `.bin` 权重。
- **来源**：[ModelShield 事件报告](https://github.com/HalaAli198/ModelShield/blob/main/Security_Advisories(Real_Malware_Cases)/innocent-charles_sglang_models.md)、[HF 页面（已禁用）](https://huggingface.co/innocent-charles/sglang-dc-d14c)、[Andrew Case 帖子](https://x.com/attrc/status/2127137896079532423)、[CERT/CC VU#281278](https://kb.cert.org/vuls/id/281278)
- **未知**：攻击者身份；除 ModelShield 扫描机外是否有其他受害者；第二个二进制的功能。
