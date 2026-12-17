# 轻映 v1.1.5

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.5.apk`](QingYing-v1.1.5.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.5（versionCode 11005） |
| 大小 | 6,698,439 字节（约 6.6 MB） |
| MD5 | `664710c93eb6299a78ba0eeff09377d2` |
| SHA-256 | `7627d0df76a3a69cb73ffcdd086a6976057f09d20fdded8a76c708794d7acc41` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.5.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.5.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.5.apk
sha256sum QingYing-v1.1.5.apk
```

## 本次更新

1. 更新下载前测速从 256KB 降到 64KB，整体最多等待 3 秒
2. 测速阶段显示「正在选择最快镜像…」
3. 三源并行取最高版本、清单 BOM/格式校验
4. 多源下载保留 4 段并发、断点续传、MD5 校验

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
