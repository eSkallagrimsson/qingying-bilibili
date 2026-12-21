# 构建产物与第三方组件说明

## 构建信息

| 项目 | 值 |
|---|---|
| 应用名 | 轻映 |
| 包名 | `com.qingying.app` |
| 版本名 | 1.1.11 |
| 版本号 | 11011 |
| 构建类型 | debug 签名（当前沿用既有签名，便于覆盖升级） |
| minSdk | 24（Android 7.0） |
| targetSdk | 34（Android 14） |
| compileSdk | 34 |

## 第三方组件

本应用使用了以下开源组件，均遵循其原有许可证：

| 组件 | 版本 | 许可证 | 用途 |
|---|---|---|---|
| AndroidX Media3 (ExoPlayer) | 1.4.1 | Apache 2.0 | 视频播放内核 |
| OkHttp | 4.12.0 | Apache 2.0 | HTTP 请求（更新下载） |
| AndroidX Core | 1.13.1 | Apache 2.0 | Android 兼容库 |

**未使用**：任何广告 SDK、统计 SDK、崩溃上报 SDK、推送 SDK。

## 网络请求说明

应用发出的所有网络请求目标域名：

| 域名 | 用途 |
|---|---|
| `api.bilibili.com` | 官方业务接口 |
| `api.live.bilibili.com` | 直播接口 |
| `api.biliapi.net` | 官方备用接口 |
| `data.bilibili.com` | 指纹接口（buvid） |
| `*.bilivideo.com` / `*.hdslb.com` | 视频流与图片 CDN |
| `raw.githubusercontent.com` / `cdn.jsdelivr.net` / `gh-proxy.com` | 版本清单与更新包下载（多源） |
| `github.com` | GitHub Release 更新包直连 |

**不存在**任何第三方统计、广告、分析类域名。

## 本地存储

| 位置 | 内容 | 卸载是否清除 |
|---|---|---|
| WebView localStorage | 设置、播放进度、登录凭证、搜索历史 | ✅ |
| `getExternalFilesDir/downloads` | 离线缓存的视频文件 | ✅ |
| `getExternalFilesDir/update` | 下载的更新安装包 | ✅ |
| 系统剪贴板 | 仅「复制诊断报告」时写入 | 系统管理 |

**不上传**上述任何数据到本应用作者或第三方服务器。

## 权限使用说明

| 权限 | 何时申请 | 用途 |
|---|---|---|
| `INTERNET` | 安装时授予 | 所有网络请求 |
| `ACCESS_NETWORK_STATE` | 安装时授予 | 判断在线/离线 |
| `FOREGROUND_SERVICE` | 安装时授予 | 后台播放、画中画 |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | 安装时授予（Android 14+） | 播放前台服务类型声明 |
| `WAKE_LOCK` | 安装时授予 | 熄屏/后台播放时保持 CPU 运行 |
| `POST_NOTIFICATIONS` | Android 13+ 运行时 | 播放控制通知 |
| `REQUEST_INSTALL_PACKAGES` | 安装更新时跳转设置 | 应用内更新 |
| `WRITE_EXTERNAL_STORAGE` | Android 9 及以下 | 离线缓存写入 |

**未申请**：定位、相机、麦克风、通讯录、短信、通话记录、读取其他应用列表。

## 签名信息

本 APK 使用 Android debug 签名，指纹如下（供校验来源使用）：

```
签名算法: SHA-256 with RSA
证书主体: CN=Android Debug, O=Android, C=US
证书 SHA-256 指纹: 26:17:5D:D0:5E:DF:87:10:F8:3E:AA:09:2B:6B:EE:BF:11:C4:71:E8:53:FC:22:D1:A6:71:81:23:16:F6:7E:CC
```

该签名是 Android 开发默认的调试签名，**不能作为来源可信的证明**。请以本仓库的 APK、MD5/SHA-256 校验值和发布记录为准。后续会安排正式签名的迁移。

## 更新机制

应用内「检查更新」并行请求以下版本清单：

```
https://raw.githubusercontent.com/eSkallagrimsson/qingying-bilibili/main/apk/version.json
https://gh-proxy.com/https://raw.githubusercontent.com/eSkallagrimsson/qingying-bilibili/main/apk/version.json
https://cdn.jsdelivr.net/gh/eSkallagrimsson/qingying-bilibili@main/apk/version.json
```

原生层并行拉取并校验清单格式，取 `versionCode` 最高的合法结果；旧慢源不会阻塞或覆盖新版本。有新版本则按 `apkUrls`（多源列表）测速择优，支持 HTTP Range 时启用 8 路分片并发下载与断点续传，下载完成后校验 `md5`，通过后调起系统安装器。GitHub Release 直连保留为手动下载兜底，应用内更新优先使用 CDN/代理镜像。

`apkUrls` 中的候选源：

| 地址 | 说明 |
|---|---|
| `cdn.jsdelivr.net/gh/...@v1.1.11/...` | jsDelivr CDN 镜像（优先） |
| `fastly.jsdelivr.net/gh/...` | jsDelivr Fastly 镜像 |
| `gcore.jsdelivr.net/gh/...` | jsDelivr Gcore 镜像 |
| `gh-proxy.com` 代理的 GitHub Releases | 国内加速镜像 |
| GitHub Releases 直连 | 手动下载/最后兜底 |

任一地址可用即可完成更新。若全部失效，应用内更新会提示失败，但**不影响正常使用**。

## 已知限制

| 限制 | 原因 |
|---|---|
| 无法去除画面水印 | 水印由 UP 主上传时压入画面，非客户端可改 |
| 不支持付费课程/充电专属 | 无对应权限，且不做越权 |
| 1080P+ 需账号本身有权限 | 遵循官方权限体系 |
| 番剧完整播放、私信、投屏、桌面小组件等尚未实现 | 保持轻量定位，按需迭代 |
| 官方接口变更可能导致功能失效 | 依赖非公开接口，无稳定性保证 |