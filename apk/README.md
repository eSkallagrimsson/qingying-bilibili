# 轻映 v1.1.11

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.11.apk`](QingYing-v1.1.11.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.11（versionCode 11011） |
| 大小 | 6,746,239 字节（约 6.8 MB） |
| MD5 | `be3d348992480c03e6c344b2cea788ff` |
| SHA-256 | `428fd5c684ce534c0ff0c1a01459277146201d4aefd071bdfad01285b1774271` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.11.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.11.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.11.apk
sha256sum QingYing-v1.1.11.apk
```

## 本次更新

1. 更新下载加速：应用内更新优先 jsDelivr / gh-proxy 镜像，GitHub Release 直连只作为手动下载兜底
2. 更新下载改为 8 路同主机分片并发，连接池扩到 12，避免默认每主机 5 个连接造成排队
3. 镜像测速优先选择 CDN/代理镜像，避免 GitHub 直连前 64KB 快、后续掉速导致更新只有几 KB/s
4. 版本清单 apkUrls 增加 jsDelivr Fastly / Gcore 备用镜像

## 安装

1. 允许「安装未知来源应用」
2. 安装 APK
3. 打开后可先不登录浏览；需要关注、收藏、弹幕、发送评论时再登录哔哩哔哩账号

## 注意

- **非官方客户端**，与哔哩哔哩官方无关联
- 仅供个人学习与技术研究，**禁止商业用途**
- 第三方客户端存在账号风险，**建议先用小号**
- 详见 [DISCLAIMER.md](../DISCLAIMER.md) 与 [COMPLIANCE.md](../COMPLIANCE.md)
- 权限、组件和网络域名详见 [BUILD-INFO.md](../BUILD-INFO.md)

---

`version.json` 为应用内更新使用的版本描述文件。
