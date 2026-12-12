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
