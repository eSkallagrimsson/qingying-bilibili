# 轻映 v1.1.13

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.13.apk`](QingYing-v1.1.13.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.13（versionCode 11013） |
| 大小 | 6,988,568 字节（约 6.8 MB） |
| MD5 | `daca7c66580ece9d47924a1e1607a270` |
| SHA-256 | `ee6802baaae07da913e8f8956eb59ae2348f43ff8b708f1ecd4ffd7eb16c111e` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.13.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.13.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.13.apk
sha256sum QingYing-v1.1.13.apk
```

## 本次更新

- 弱网播放对齐 BiliPai 并自动切换多 CDN；未登录支持 1080P 试用轨；动态支持转发视频、分享视频与直播预约；修复滑动评论时弹幕粘滞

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
