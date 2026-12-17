# 轻映 v1.1.6

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.6.apk`](QingYing-v1.1.6.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.6（versionCode 11006） |
| 大小 | 6,907,965 字节（约 6.6 MB） |
| MD5 | `0400435fd272f7ba776ab220c51c98d2` |
| SHA-256 | `3da89fe5ee3a03cb10be0a1f779fe1fd379b018e9c5f0332f5be41d60813450d` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.6.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.6.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.6.apk
sha256sum QingYing-v1.1.6.apk
```

## 本次更新

1. 视频封面不再显示「不感兴趣」和「拉黑 UP 主」按钮
2. 长按视频卡片后从底部面板选择操作，支持不感兴趣（可撤销）与拉黑 UP 主
3. 视频卡片、排行榜卡片和 UP 空间投稿卡片统一支持长按操作
4. 长按操作会阻止网页文字选择，避免系统选择手柄干扰
5. 更新清单格式继续保持对旧版客户端的兼容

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
