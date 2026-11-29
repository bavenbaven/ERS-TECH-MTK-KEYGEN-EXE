# ERS TECH MTK KEYGEN · 安装包下载

> MTK 日志 → `keys.json` 在线生成工具（网页版 + 单机版）

## 官方下载（推荐）

| 用途 | 地址 |
|---|---|
| **单机版 EXE（最新）** | https://ers-tech.net/mtk/download |
| **在线网页版** | https://ers-tech.net/mtk |
| **授权中心 / 卡密** | https://ers-tech.net/lic |
| **卡密购买** | https://ers-tech.net/faka |

## 当前版本

最新版本号、大小、SHA256、更新说明，请见本仓库的 [`releases.json`](releases.json)（与官网实时一致）。

也可以在浏览器打开版本接口查看：

```
https://ers-tech.net/mtk/api/version
```

## 版本策略

- 始终保留最近 **2 个**版本（当前版 + 上一版），本仓库与服务器同步
- 下载指定版本：`https://ers-tech.net/mtk/download?v=<版本号>`
- 更旧的版本会下线（返回 404）
- 客户端启动时会自动检测新版本并提示一键更新

## 单机版说明

- 免安装，双击即用（需 .NET Framework 4.x，Windows 自带）
- 与网页版 **共用同一套账号密码**、同一份授权
- 同一账号换电脑登录有冷却限制，请勿多人共用
- 首次登录后可勾选「记住账号和密码」（DPAPI 本机加密，换电脑无效）

## 校验文件

```powershell
Get-FileHash "ERS TECH MTK KEYGEN v<版本号>.exe" -Algorithm SHA256
```

把结果与 [`releases.json`](releases.json) 里的 `sha256` 对比，一致即未被篡改。

## 版权

本软件为 ERS TECH 商业软件，仅授权用户可运行。未经授权不得分发、反编译或转售。
