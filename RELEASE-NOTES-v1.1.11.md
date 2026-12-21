# 轻映 v1.1.11 更新说明

**版本号**：1.1.11（versionCode 11011）
**安装包**：`QingYing-v1.1.11.apk`
**大小**：6,746,239 字节
**MD5**：`be3d348992480c03e6c344b2cea788ff`

---

1. 更新下载加速：应用内更新优先 jsDelivr / gh-proxy 镜像，GitHub Release 直连只作为手动下载兜底
2. 更新下载改为 8 路同主机分片并发，连接池扩到 12，避免默认每主机 5 个连接造成排队
3. 镜像测速优先选择 CDN/代理镜像，避免 GitHub 直连前 64KB 快、后续掉速导致更新只有几 KB/s
4. 版本清单 apkUrls 增加 jsDelivr Fastly / Gcore 备用镜像

---

非官方客户端，仅供个人学习与技术研究，禁止商业用途。
存在账号风险，建议先用小号。详见 DISCLAIMER.md 与 COMPLIANCE.md。
