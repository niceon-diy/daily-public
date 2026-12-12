# Windows 本地 Claude Code：Playwright MCP 安装与验证

适用：Windows PowerShell、已安装 Node.js 和 Claude Code，且 Claude Code 已成功回复消息。只在组织允许的环境下进行安装和浏览器自动化。

按步骤执行，每一步确认成功后再继续。无需管理员权限或修改 Windows 全局执行策略；如遇组织限制，请按管理规定处理。

## 1. 进入测试目录，确认现有环境

先退出正在运行的 Claude Code（输入 `/exit`），然后在普通 PowerShell 中执行：

```powershell
Set-Location "D:\workspace\000_claude_test" -ErrorAction Stop
node --version
npm.cmd --version
claude mcp list
```

确认 Node.js（20 或更高）和 npm 有版本号。若 playwright 已注册并正常连接，可跳过重复注册；若有异常先排查，不重复覆盖。

## 2. 安装 Playwright 库

```powershell
npm.cmd install playwright
```

在测试目录安装，不修改其他已有项目。确认没有安装错误。

## 3. 安装浏览器组件

```powershell
npx.cmd playwright install
```

下载可能需要几分钟。失败时先检查网络、代理、证书或组织审批，不关闭证书验证。

## 4. 注册 Playwright MCP（用户范围）

仅当尚未注册 playwright 时执行：

```powershell
claude mcp add --scope user --transport stdio playwright -- npx -y @playwright/mcp@latest
```

用户范围便于在多个自己的工作目录中使用。依组织要求使用批准的包版本。

## 5. 检查 MCP 连接

```powershell
claude mcp list
```

确认 playwright 显示 Connected（已连接）。如果失败，先查看具体错误，不修改系统安全策略。

## 6. 启动 Claude Code，进行只读测试

```powershell
claude
```

在 Claude Code 中输入以下提示词（确认目标网址可访问且允许使用）：

```text
请使用 Playwright MCP 打开 https://example.com，只读取网页标题和正文第一段，不修改网页，不提交任何信息。完成后用中文回复结果。
```

确认实际浏览器调用成功且能读取页面内容，然后再测试已获授权的业务网页。Playwright 默认使用独立的浏览器配置；登录需本人按组织要求操作，不把密码、验证码、Cookie 或令牌交给 AI，也不要将内部资料传到未经批准的服务或仓库。浏览器在本地运行，但模型处理的网页内容可能发送给已配置的 AI 服务。

## 7. 实际业务验证（只读）

在已启动的 Claude Code 会话中输入以下提示词，将网址替换为组织允许 AI 读取、本人有访问权限的业务页面地址：

```text
请使用 Playwright MCP 打开以下网址，
读取网页标题和正文，并用中文总结主要内容。
只读取，不修改任何内容，不提交信息。
如果需要登录，请暂停等待我手动登录。

网址：这里粘贴实际网址
```

不要把业务网址、登录凭证或内部页面内容保存到公开仓库。请仅使用组织批准的浏览器、AI 服务和数据访问方式。

## 公开参考资料

- https://github.com/microsoft/playwright-mcp
- https://code.claude.com/docs/en/mcp
- https://playwright.dev/docs/browsers
