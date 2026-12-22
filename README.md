# 星轨 Orbit

Windows x64 原生 AI 协作工作台。这里提供正式便携包、版本说明和签名更新清单。

**[下载 Orbit 3.2.0 Windows x64 完整包](https://github.com/Taishanglaozhenjun/orbit-releases/releases/download/v3.2.0/Orbit-3.2.0-Windows-x64.zip)**　·　[查看最新版本](https://github.com/Taishanglaozhenjun/orbit-releases/releases/latest)

## 第一次使用

1. 在发布页的 Assets 中下载文件名以 `-Windows-x64.zip` 结尾的完整包。GitHub 自动生成的 Source code 只包含仓库说明。
2. 若已在使用旧版，请先处理完任务和审批，再从系统托盘退出。3.1.3 及更早版本需手动升级一次。
3. 将整个 ZIP 解压到可写的文件夹，保留 `app`、`runtime` 和 `cli` 子目录，双击 `Orbit.exe`。使用更新功能无需另装 Python、Git 或 GitHub 客户端。
4. 在「接入指南」配置自己的 AI，或使用信任的主机发来的一次性邀请码配对。请勿将邀请码、令牌或个人资料公开。

## 开启云端更新

点击左下角版本号进入「版本发布中心」。已配对的客户端可以从在线的发布主机接收签名仓库地址。若仓库栏为空，填入下面这行并保存。

```text
Taishanglaozhenjun/orbit-releases
```

默认仅提醒。如需无人值守安装，请选择「自动下载，空闲时安装」并保存。工作台运行时约每 5 分钟检查一次，也可手动检查。保存好草稿，返回对话首页后关闭窗口收至托盘。空闲约 60 秒后可自动安装新版。进行中的任务、对话和待审批请求会推迟安装。

发布主机离线时，已配置的工作台仍可通过 GitHub 获取更新。远程使用主机上的模型仍需要主机在线。自动安装从 3.2.0 起支持，只会安装高于本机版本的更新。

## 核验 3.2.0

完整包的 SHA-256 为 `15f6541863e631768fba0093d31221d60eea88906b0831192b7069ae806b4d53`。Windows PowerShell 可用 `Get-FileHash` 核对。首次安装请选择可信来源。后续版本由工作台使用内置发布公钥核对签名和文件内容。

`orbit.json` 和增量附件供更新程序使用，无需手动解压。