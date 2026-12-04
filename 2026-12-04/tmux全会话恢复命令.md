# tmux 全会话恢复命令（2026-12-04）

根据今日 tmux ls 截图和 11 月 30 日版更新，共 17 个会话，新增 024。截图中均显示 attached，但这不代表 Claude 进程一定仍在运行。

## 查看会话

```bash
tmux ls
```

## 逐个恢复（每个终端执行一条）

编号会话使用唯一前缀即可，不必输入完整日文名称。若以后同一编号出现多个会话，请使用 tmux ls 确认完整名称。024 为新增会话，使用编号前缀避免名称转录误差。

### teamLeader

```bash
tmux attach -t teamLeader
```

### 006_項目追加調査

```bash
tmux attach -t 006
```

### 007_項目追加調査

```bash
tmux attach -t 007
```

### 008_teamMate_日常

```bash
tmux attach -t 008
```

### 009_teamMate_調査

```bash
tmux attach -t 009
```

### 011_AI駆動開発_単体テスト

```bash
tmux attach -t 011
```

### 012_AI駆動開発_連結テスト

```bash
tmux attach -t 012
```

### 015_ソース分析

```bash
tmux attach -t 015
```

### 016_調査_単純再ラン

```bash
tmux attach -t 016
```

### 017_調査_helix-feedback-loop-ForReference

```bash
tmux attach -t 017
```

### 018_AI駆動開発_エージェント実装調査

```bash
tmux attach -t 018
```

### 019_項目追加個別設計

```bash
tmux attach -t 019
```

### 020_項目追加_対応一覧template作成

```bash
tmux attach -t 020
```

### 021_項目追加_コンフルと資料管理

```bash
tmux attach -t 021
```

### 022_playwright-tests

```bash
tmux attach -t 022
```

### 024（新增）

```bash
tmux attach -t 024
```

### STD99999

```bash
tmux attach -t STD99999
```

## 其他操作

- 已 attached 也可以直接 attach；如确实需要断开旧客户端并接管，使用 `tmux attach -d -t 024`。
- 不需要提前 cd。退出界面但保持进程运行：依次按 Ctrl+B、D。
- 若已在 tmux 内，可用 `tmux switch-client -t 024` 切换。
- 若 Claude 已退出，在原工作目录执行 `claude --continue` 或 `claude --resume` 选择历史会话；不要无故新建 tmux 或重启 Claude。
- 本文仅包含恢复命令，不含主机、账号、实际会话 ID 或截图；未在实际 VM 执行验证。
