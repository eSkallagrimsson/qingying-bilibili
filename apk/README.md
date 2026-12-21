# 轻映 v1.1.10

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.10.apk`](QingYing-v1.1.10.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.10（versionCode 11010） |
| 大小 | 7,120,553 字节（约 6.8 MB） |
| MD5 | `c2e03633bb139b92217614665d1876c1` |
| SHA-256 | `54ef9e64d87c21d8207e942fb92218f04ec1d87fb40f4d953026d5bf94029a62` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.10.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.10.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.10.apk
sha256sum QingYing-v1.1.10.apk
```

## 本次更新

1. 合并 1.1.9 与 1.1.10 本地改动，统一发布为 v1.1.10
2. 搜索支持 b23.tv / bili2233.cn 短链、BV/av、完整链接与分 P 直达，覆盖系统分享、消息链接、外部 VIEW 和 bilibili:// 入口
3. 搜索缓存与联想缓存延迟合并写入，清理时同步清空内存与持久化缓存；关注筛选失败提示与重试
4. 自动连播预取下一集详情和清晰度/流地址，保留 3 次重试、任务链保护、错误分类和通知栏重试
5. 播放器错误后支持手动重试，修复首次准备失败重试成功后的回调补发并同步按钮文案
6. 播放进度增加原生镜像、按时间戳合并、最多 100 条、边界夹紧，全屏切集/切清晰度/切后台/退出前保存
7. 离线缓存增加重复任务保护、一键清理已完成和批量操作刷新
8. 设置搜索增加清空按钮和离页清理；修复清理搜索/观看记录缓存时内存与原生进度镜像的一致性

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
