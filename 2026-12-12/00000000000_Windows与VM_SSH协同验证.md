# Windows Claude Code 与 VM Claude Code：SSH 协同验证

目标：确认 Windows 本地与实际开发 VM 能否通过现有、获准的 SSH 通道交接成果物。能登录 SSH 不等于公司允许文件传输；文件双向传输须符合组织规定。

拟定分工：VM 上的 AI 生成设计成果和测试脚本 → Windows 上的 AI 接收并执行测试 → 将结果和 Evidence 通过组织批准的渠道交回 VM。

## 第一步：验证实际开发 VM 的 SSH 连接（现在只执行这一步）

在普通 Windows PowerShell 中运行，不需要管理员权限，不需要修改 SSH 配置。输入平时 VS Code Remote SSH 使用的实际开发 VM 的 Host 别名；不要把用于其他用途的服务器当成开发 VM。

```powershell
Set-Location "D:\workspace\000_claude_test" -ErrorAction Stop
$VmHost = Read-Host "Enter your approved development VM SSH Host alias"
if ($VmHost -notmatch "^[A-Za-z0-9][A-Za-z0-9._-]*$") { throw "Use the configured SSH Host alias only." }
ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes $VmHost "echo SSH_OK"
if ($LASTEXITCODE -ne 0) { throw "SSH check failed. Stop and check the approved SSH configuration." }
```

预期看到 `SSH_OK`。该命令只验证远端命令执行能力，不读取业务文件、不修改远端业务数据。若连接或认证失败，先确认实际开发 VM 的别名、网络和公司批准的认证流程；不关闭 SSH 主机密钥校验。

## 第二步：验证无业务内容的双向文件传输（确认公司允许后才执行）

在第一步成功的同一个 PowerShell 窗口执行。仅创建独立、随机名称的测试目录和一个无敏感内容的文本文件，不覆盖现有项目。

```powershell
$RunId = [guid]::NewGuid().ToString("N")
$LocalDir = Join-Path (Get-Location).Path "ssh-test-$RunId"
$RemoteDir = "claude-ssh-test-$RunId"
New-Item -ItemType Directory -Path $LocalDir -ErrorAction Stop | Out-Null
$SourceFile = Join-Path $LocalDir "from-windows.txt"
$ReturnFile = Join-Path $LocalDir "from-vm.txt"
Set-Content -LiteralPath $SourceFile -Value "SSH_TEST_$RunId" -Encoding Ascii -ErrorAction Stop
ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes $VmHost "mkdir -m 700 -- $RemoteDir"
if ($LASTEXITCODE -ne 0) { throw "Remote directory creation failed." }
scp -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes $SourceFile "${VmHost}:$RemoteDir/from-windows.txt"
if ($LASTEXITCODE -ne 0) { throw "Upload failed. Stop." }
scp -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes "${VmHost}:$RemoteDir/from-windows.txt" $ReturnFile
if ($LASTEXITCODE -ne 0) { throw "Download failed. Stop." }
if ((Get-FileHash -LiteralPath $SourceFile -Algorithm SHA256 -ErrorAction Stop).Hash -eq (Get-FileHash -LiteralPath $ReturnFile -Algorithm SHA256 -ErrorAction Stop).Hash) {
    Write-Host "SSH_FILE_ROUNDTRIP_OK"
} else { throw "File integrity check failed." }
```

预期看到 `SSH_FILE_ROUNDTRIP_OK`，表示这次测试文件上传、下载和完整性验证成功。测试目录会保留，不自动删除任何文件。若 SCP 被禁止或失败，不尝试绕过限制。

## 第三步：让 Windows 的 Claude Code 自己验证 SSH

在本地测试目录启动 Claude Code（如果已经在运行，就直接使用当前会话）。

```powershell
claude
```

复制以下提示词，将 SSH 别名仅在本地替换：

```text
请验证你能否通过本地命令行调用已有的 OpenSSH 客户端，连接我指定的、已获准的开发 VM。
SSH Host 别名：在这里填写实际别名
仅执行 ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=yes <Host别名> "echo SSH_OK"。
只报告 SSH_OK 或失败原因。不要读取业务文件、SSH 私钥、密码或令牌，不要修改 SSH 配置，也不要传输文件。
```

连接和传输验证成功后，下一步再确认 VM 中现有测试 Agent 的交付文件格式、批准的交接目录和 Windows 上的执行方式；不能提前假定两套 Claude 共享会话或记忆。

公开 Git 仅保存通用命令和提示词，不保存真实公司域名、账号、密钥、内部文件、测试结果或截图。

参考：https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_overview
