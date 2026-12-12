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

## 最后一步：创建本地开发工作区并启动 Claude Code

退出之前正在等待目录信任确认的 Claude Code，回到 PowerShell。下面整段可以一次复制执行：

```powershell
Set-Location "D:\workspace" -ErrorAction Stop
New-Item -ItemType Directory -Path "000_claude_test","200_agent_development","300_screen_development" -Force -ErrorAction Stop | Out-Null
Set-Location "D:\workspace\000_claude_test" -ErrorAction Stop
claude
```

| 目录 | 用途 |
|---|---|
| 000_claude_test | 学习、实验和安装验证 |
| 200_agent_development | Agent 开发 |
| 300_screen_development | 画面开发 |

已有目录和文件保持原状，不移动、不删除、不覆盖文件。项目内部的 context、src、agents、result、tests 等子目录按实际需要建立。

启动后，确认提示中的路径是测试目录，并且目录内容可信，再选择 Yes, I trust this folder。进入后输入“你好，请只回复 OK”，确认模型能够正常响应。仅在组织批准的 API 网关和数据使用范围内测试。

## PowerShell 脚本执行权限排查（只读）

```powershell
Get-ExecutionPolicy -List
```

只查看各级执行策略，不修改系统配置。若设备受组织策略管理，请遵循组织要求。

## 默认执行策略导致认证辅助脚本无法执行时

如果 Windows PowerShell 各级执行策略均为 Undefined，默认可能是 Restricted。若组织批准对该可信脚本使用手顺中的会话级 ExecutionPolicy 参数，可在现有 settings.json 的 apiKeyHelper 命令中仅将以下前缀：

```text
powershell -NoProfile -File
```

替换为：

```text
powershell -NoProfile -ExecutionPolicy Bypass -File
```

后面的脚本路径及其他 JSON 设置保持原样。不要修改系统或用户级执行策略。保存后重新启动应用测试。

## 自动修改认证辅助命令（无需手工编辑 JSON）

仅在组织允许对其提供的可信认证脚本使用会话级 ExecutionPolicy 参数时执行。先退出 Claude Code，保存并关闭配置文件编辑器。在普通 PowerShell 中完整复制执行以下代码，不需要管理员权限。

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $path = Join-Path $HOME '.claude\settings.json'
    $cfg = [System.IO.File]::ReadAllText($path) | ConvertFrom-Json
    $old = 'powershell -NoProfile -File '
    $new = 'powershell -NoProfile -ExecutionPolicy Bypass -File '

    if ($cfg.apiKeyHelper -and $cfg.apiKeyHelper.StartsWith($new)) {
        Write-Host 'Already configured.'
    } elseif ($cfg.apiKeyHelper -and $cfg.apiKeyHelper.StartsWith($old)) {
        Copy-Item -LiteralPath $path -Destination "$path.bak_$(Get-Date -Format yyyyMMdd_HHmmss_fff)"
        $cfg.apiKeyHelper = $new + $cfg.apiKeyHelper.Substring($old.Length)
        $json = $cfg | ConvertTo-Json -Depth 100
        [System.IO.File]::WriteAllText($path, $json, [System.Text.UTF8Encoding]::new($false))
        Write-Host 'OK: settings.json updated.'
    } else {
        throw 'Unexpected apiKeyHelper configuration; no changes made.'
    }

    Set-Location 'D:\workspace\000_claude_test'
    claude
}
```

这段代码只修改已有的 apiKeyHelper 命令前缀，保留脚本路径、网关及模型配置，且不显示密钥，不更改系统或用户级 PowerShell 执行策略。重新启动后用不含敏感内容的简单消息测试。

## 已手动修改配置后的启动测试

保存 settings.json，关闭原 Claude Code 进程。在 PowerShell 中复制执行：

```powershell
cd D:\workspace\000_claude_test
claude
```

进入以后输入 `你好，请只回复 OK`，确认是否正常回复。
