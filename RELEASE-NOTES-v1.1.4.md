# 轻映 v1.1.4 更新说明

**版本号**：1.1.4（versionCode 11004）  
**安装包**：`QingYing-v1.1.4.apk`  
**大小**：6,698,211 字节  
**MD5**：`0c4f347d9c4c81a0f0ec738c5a6f8887`  
**SHA-256**：`a81e2fa84f95c4aaf6e85bba05e4b991fc0036d376de5ad7bed6b607a952036d`

---

## 本次更新

### 在线更新

1. 版本清单改为 GitHub Raw、gh-proxy、jsDelivr 三源并行请求，取 `versionCode` 最高的合法结果
2. 移除已过期的旧静态更新源，避免旧清单把更新误判为「已是最新」
3. 原生层增加清单 JSON 校验、缓存穿透与超时控制，慢源不会阻塞更新
4. 更新包下载源改为 GitHub Release 直连 + gh-proxy + jsDelivr，下载前自动测速择优
5. 保留 4 段并发下载、断点续传与 MD5 校验

### 同时包含

- 自动连播：多 P 下一 P、合集下一集、相关推荐兜底
- 片尾 5 秒「即将播放」倒计时，可取消或立即播放
- 自动连播相关推荐开关
- 预加载下一条视频详情

---

非官方客户端，仅供个人学习与技术研究，禁止商业用途。  
存在账号风险，建议先用小号。详见 [DISCLAIMER.md](DISCLAIMER.md) 与 [COMPLIANCE.md](COMPLIANCE.md)。
