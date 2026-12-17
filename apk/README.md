# 轻映 v1.1.2

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.2.apk`](QingYing-v1.1.2.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.2（versionCode 11002） |
| 大小 | 6,844,071 字节（约 6.6 MB） |
| MD5 | `672e9b75f18bc3fd38c66d9b76e29882` |
| SHA-256 | `ef8694b9cd95b77532b19bf1af658a6287336242fe214a3a8e447720cd06f579` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.2.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.2.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.2.apk
sha256sum QingYing-v1.1.2.apk
```

## 本次更新

1. 自动连播升级：多 P 下一 P、合集下一集、相关推荐兜底
2. 片尾新增 5 秒倒计时面板，可取消或立即播放
3. 提前预加载下一条视频详情，切集更快
4. 设置新增「连播相关推荐」开关
5. 修复自动连播失败后的状态残留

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
