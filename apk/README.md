# 轻映 v1.1.8

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.8.apk`](QingYing-v1.1.8.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.8（versionCode 11008） |
| 大小 | 7,138,216 字节（约 6.8 MB） |
| MD5 | `dbe3ad23a1d900a8d6d1f00fe9f24659` |
| SHA-256 | `ad1f412fccacdf545b1927feafeed13e320f02b49a5e095b8c42a9a75950e4cc` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.8.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.8.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.8.apk
sha256sum QingYing-v1.1.8.apk
```

## 本次更新

1. 评论点赞、播放器音量/更多/全屏及输入栏按钮改为矢量图标
2. 播放器清晰度、倍速、定时提示改为跟随主题的原生 HUD
3. 原生播放器设置面板跟随浅色/深色主题
4. 点赞、投币、收藏、发送、设置开关加入触感反馈与轻动效
5. 标记广告按钮收回到合适尺寸，文案改为标记广告起点/终点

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
