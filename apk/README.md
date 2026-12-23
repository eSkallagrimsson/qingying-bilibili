# 轻映 v1.1.12

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.12.apk`](QingYing-v1.1.12.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.12（versionCode 11012） |
| 大小 | 6,976,262 字节（约 6.8 MB） |
| MD5 | `0790fa1eec94ad574d3e9479a80eb80a` |
| SHA-256 | `86e775b506b57aa8b34d11790db4ae49fe22bc4e3ad74d5fc63e06ad941a5ecc` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.12.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.12.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.12.apk
sha256sum QingYing-v1.1.12.apk
```

## 本次更新

1. 首页分区频道支持持续下滑分页、顶部下拉刷新和点击当前页签换一批
2. 修复分区推荐流作者字段显示 [object Object] 的问题
3. 动态正文支持 rich_text_nodes 表情图片正常显示
4. 播放加载预取当前视频地址，首帧缓冲降低，减少起播等待
5. 后台播放稳定后重置重试预算、增加重连次数与 CPU 唤醒锁，降低长时后台中断
6. 长按卡片拉黑阈值提高到 700ms / 18px，降低误触
7. 切换视频首帧前遮挡旧画面，修复上一支视频残影
8. 修复返回键层级：评论大图先关闭，详情页按返回直接回上一界面
9. 评论/动态图片支持长按保存到本机相册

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
