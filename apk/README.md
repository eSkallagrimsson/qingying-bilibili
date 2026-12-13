# 轻映 v1.0.102

一个自用的哔哩哔哩 Android 第三方客户端。

## 下载

**安装包**：[`QingYing-v1.0.102.apk`](QingYing-v1.0.102.apk)

| 项目 | 值 |
|---|---|
| 版本 | 1.0.102 |
| 大小 | 6,621,743 字节（6.5 MB） |
| MD5 | `dfadaf1da9a68e074971e651702f1b08` |
| 最低系统 | Android 7.0（API 24） |
| 目标系统 | Android 14（API 34） |

## 校验

下载后建议核对 MD5：

```bash
# Linux / macOS
md5sum QingYing-v1.0.102.apk

# Windows PowerShell
Get-FileHash QingYing-v1.0.102.apk -Algorithm MD5
```

应输出 `dfadaf1da9a68e074971e651702f1b08`。

## 本次更新

1. 1. 搜索改走 B 站 App 官方签名通道，一次请求拿到视频和 UP 主，不再触发网页搜索的验证挑战
2. 2. 统一风控拦截判定：遇到 412/403 立即切换备用通道，不再无意义重试
3. 3. 搜索、播放地址等接口的通道降级逻辑共用同一套骨架，稳定性更好

## 安装

1. 允许「安装未知来源应用」
2. 安装 APK
3. 打开后登录哔哩哔哩账号

## 注意

- **非官方客户端**，与哔哩哔哩官方无关联
- 仅供个人学习与技术研究，**禁止商业用途**
- 存在账号风险，**建议先用小号**
- 见 [DISCLAIMER.md](../DISCLAIMER.md) 与 [COMPLIANCE.md](../COMPLIANCE.md)

---

`version.json` 为应用内更新使用的版本描述文件。
