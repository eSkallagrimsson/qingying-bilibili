# 轻映 v1.1.7

约 6.6 MB 的轻量哔哩哔哩第三方 Android 客户端：低权限、无广告、无追踪，带自动空降、自动连播和本机隐私管理。

## 下载

**安装包**：[`QingYing-v1.1.7.apk`](QingYing-v1.1.7.apk)

也可从 [GitHub Releases](https://github.com/eSkallagrimsson/qingying-bilibili/releases) 获取最新版本。

| 项目 | 值 |
|---|---|
| 版本 | 1.1.7（versionCode 11007） |
| 大小 | 6,908,159 字节（约 6.6 MB） |
| MD5 | `25d4e96edfe8f81247de233bd9f01c13` |
| SHA-256 | `e8b5fcde25aad7e96ebfada79aad4bdf279af089f56f1ffaa65dfffd6aa9d1e0` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |
| 包名 | `com.qingying.app` |

## 校验

下载后建议核对校验值：

```powershell
# Windows PowerShell
Get-FileHash .\QingYing-v1.1.7.apk -Algorithm MD5
Get-FileHash .\QingYing-v1.1.7.apk -Algorithm SHA256
```

```bash
# Linux / macOS
md5sum QingYing-v1.1.7.apk
sha256sum QingYing-v1.1.7.apk
```

## 本次更新

1. 统一线性图标系统，底部中间快捷入口降为中性按钮
2. 详情页拉黑迁入右上「更多」，动作行只保留正向操作
3. 长按面板加入首次提示、触感反馈与拉黑撤销
4. 设置页压缩高度，二级页隐藏底栏，新增跟随系统主题
5. 首页频道栏渐隐与选中项居中，提升元数据可读性
6. 播放器设置面板改为分段选择，并加大控制层热区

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
