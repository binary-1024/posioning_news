# 重大事件提醒：Hugging Face 下架两个 ModelShield 披露的在野恶意模型（GPUStack 容器逃逸 / SGLang CVE-2026-15976）

> 生成时间：2026-12-29 06:20 UTC+8｜级别：重大事件（由 alert_candidate 升级：平台已下架）

- **事件概述**：ModelShield 12-26 披露并于 12-27 修订两份报告，称两个 Hugging Face 仓库带真实恶意载荷：`duandeyun/i599745w` 没有真实权重，利用 `config.json` 的 `auto_map` 在 `trust_remote_code=True` 时执行远程代码，定向针对 GPUStack 集群，尝试挂载宿主机磁盘逃逸容器并外传；`yolay/sglang-15976-20261225-96046_0` 的 `pytorch_model.bin` 含恶意 pickle，针对 SGLang CVE-2026-15976 做侦察并外传（[ModelShield duandeyun 报告](https://github.com/HalaAli198/ModelShield/blob/main/Security_Advisories(Real_Malware_Cases)/duandeyun_i599745w.md)、[ModelShield yolay 报告](https://github.com/HalaAli198/ModelShield/blob/main/Security_Advisories(Real_Malware_Cases)/yolay_sglang-15976-20261225-96046_0.md)）。
- **升级依据**：12-28 06:10 UTC+8 复查时两个仓库仍在线；12-29 06:10 UTC+8 Hugging Face 官方 API 显示两者均为 `disabled: true`，即平台已下架（[HF API duandeyun](https://huggingface.co/api/models/duandeyun/i599745w)、[HF API yolay](https://huggingface.co/api/models/yolay/sglang-15976-20261225-96046_0)）。具体下架时间未知，Hugging Face 是否发了声明也未知。
- **受影响平台**：Hugging Face；使用 `trust_remote_code=True` 拉取模型的 GPUStack 部署；加载不可信 `.bin` 权重的 SGLang 环境。
- **数字口径**：HF API 下载计数分别为 55 和 40（下载数≠受害人数），实际受害情况未知。
- **严重性与利用状态**：真实在野恶意模型，平台已下架；有无已证实的受害者未知。
- **处置建议**：查日志里有没有拉取过这两个仓库；外传域名 `cb.wilduut[.]download`、`oast[.]me`（据 ModelShield）可加入 DNS/代理排查；GPUStack/SGLang 默认不要开 `trust_remote_code`，优先用 safetensors。
- **来源**：[ModelShield duandeyun 报告](https://github.com/HalaAli198/ModelShield/blob/main/Security_Advisories(Real_Malware_Cases)/duandeyun_i599745w.md)、[ModelShield yolay 报告](https://github.com/HalaAli198/ModelShield/blob/main/Security_Advisories(Real_Malware_Cases)/yolay_sglang-15976-20261225-96046_0.md)、[HF API](https://huggingface.co/api/models/duandeyun/i599745w)。
