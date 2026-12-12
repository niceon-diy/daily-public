# Windows Claude Code：PATH 设置

打开「環境変数」→上半部分「ユーザー環境変数」→选中 Path →「編集」→「新規」。添加以下一项，保留所有原有路径。

```text
%USERPROFILE%\.local\bin
```

保存后关闭旧终端，重新打开 PowerShell，执行以下命令确认版本：

```powershell
claude --version
```
