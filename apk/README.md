# 轻映 v1.1.4

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.4.apk`](QingYing-v1.1.4.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.4（versionCode 11004） |
| 大小 | 6,845,185 字节（约 6.6 MB） |
| MD5 | `40bc9caa26a0a668db32dec04fc89bac` |
| SHA-256 | `bfc5c5f8f261b6b140ab856131280e6f31e3056200722134020ec24ed6afef05` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.4.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.4.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.4.apk
sha256sum QingYing-v1.1.4.apk
```

## 本次更新

1. 在线更新改为 GitHub Raw / gh-proxy / jsDelivr 三源并行，自动取最高版本
2. 移除已过期的旧静态更新源，避免旧清单把更新误判为「已是最新」
3. 版本清单增加格式校验、缓存穿透与超时控制
4. 更新包下载源改为 GitHub Release 直连 + gh-proxy + jsDelivr，自动测速择优
5. 保留 4 段并发、断点续传和 MD5 校验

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
