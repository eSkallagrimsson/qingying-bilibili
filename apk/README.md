# 轻映 v1.1.1

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.1.apk`](QingYing-v1.1.1.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.1（versionCode 11001） |
| 大小 | 6,896,950 字节（约 6.6 MB） |
| MD5 | `47bd2b80e6f2f40236922155681e6efb` |
| SHA-256 | `ace3fbd62a199918398b2d1725fb3e93358429ff065678870bfe73d914d8f14c` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.1.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.1.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.1.apk
sha256sum QingYing-v1.1.1.apk
```

## 本次更新

1. 播放器 `⋯` 更多菜单改为深色底部面板
2. 不感兴趣按钮缩小，隐藏后支持撤销
3. 二级页隐藏全局搜索栏，改为返回 + 标题
4. 输入框聚焦、键盘弹出时隐藏底部导航
5. 弹幕关闭时同步隐藏输入条
6. 详情页播放提示可手动关闭
7. 离线缓存新增仅 Wi-Fi 下载、剩余空间显示与删除二次确认
8. 画中画释放方向锁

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
