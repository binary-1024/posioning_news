# 【重大事件·已提醒事件升级】Milvus 官方 Docker Hub latest 镜像被植入凭据窃取程序（2027-01-01）

- **概述**：2026-12-22 09:08 UTC 至 12-31 02:52:45 UTC，未授权方向 Docker Hub `milvusdb` 仓库推送恶意 `latest` 镜像（linux/amd64）。这是 12-23 已提醒的 PyMilvus 3.0.6 被劫持事件的性质升级。
- **受影响**：`milvusdb/milvus:latest`、`milvus-operator:latest`、`milvus-backup:latest`、`milvus-config-tool:latest` 已确认；`etcd:latest`、`milvus-dev:latest` 尚未确认，按受影响处理；版本号标签抽查未见恶意代码。
- **载荷**：`beacon-agent`（Go）包住入口点，收集环境变量、配置与 .env、云凭据、元数据服务凭据、kubeconfig 和 K8s Secrets，外传到 `66[.]179[.]31[.]215`，约每 6 小时一次。
- **利用状态**：镜像已公开分发约 9 天；12-31 已恢复 tag。受害规模**未知**，攻击者如何取得推送权限**未知**。
- **处置**：停掉相关容器；轮换其可访问的全部云、K8s 与应用凭据；用版本号标签重建；清理缓存、内部镜像仓库和派生镜像。
- **来源**：[Milvus 安全公告](https://milvus.io/blog/milvus-docker-images-security-advisory.md)、[Corgea](https://corgea.com/research/milvus-docker-hub-latest-images-credential-stealer-december-2026)、[HOL](https://hol.org/blog/milvus-docker-latest-credential-stealer)
