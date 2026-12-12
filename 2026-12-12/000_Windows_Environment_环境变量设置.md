# Windows 环境变量设置

按手顺书设置以下三个变量。当前画面下方系统环境变量不可编辑，先在上方「ユーザー環境変数」点击「新規」，逐项输入。

## 1. 证书

変数名
```text
NODE_EXTRA_CA_CERTS
```

変数値
```text
%USERPROFILE%\nriswg_setup\module\nri_certificates.pem
```

## 2. HTTP 代理

変数名
```text
HTTP_PROXY
```

変数値
```text
http://nriswg.nri.co.jp:8080
```

## 3. HTTPS 代理

変数名
```text
HTTPS_PROXY
```

変数値
```text
http://nriswg.nri.co.jp:8080
```

三个设置完成后点击 OK，并重新打开 CMD 或 PowerShell，使新环境变量生效。
