# Windows PowerShell DryRun（预演）

在已解压的、可信的安装脚本目录中打开 PowerShell，执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -DryRun
```

先确认预演结果，再按原手顺正式安装。

## 第二步：正式安装（DryRun 成功后）

在同一个 PowerShell 窗口执行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

## 第三步：安装后检查（启动前）

打开新的 PowerShell，确认命令可用，并检查配置中是否有 API 服务地址（不显示地址或密钥）：

```powershell
claude --version
[bool]((Get-Content "$HOME\.claude\settings.json" -Raw | ConvertFrom-Json).env.ANTHROPIC_BASE_URL)
```

第二条返回 True 表示配置项存在；仍需确认它是组织指定的地址。False 表示缺少该配置项，先按组织手顺确认，不要直接启动。

## 打开现有配置文件

```powershell
notepad "$HOME\.claude\settings.json"
```

仅补充组织确认的服务地址和模型配置，保留已有 apiKeyHelper 和其他配置。不要填写静态 API Key，不要公开组织配置或密钥。
