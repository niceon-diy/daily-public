# tmux 全会话恢复命令（2026-11-30）

根据 `tmux ls` 截图逐项核对的 16 个完整会话名（保留日文、大小写及下划线）。每个终端选择一条执行；不要一次性执行全部。

## 查看会话

```bash
tmux ls
```

## 逐个恢复（完整名称）

```bash
tmux attach -t 'teamLeader'
```

```bash
tmux attach -t '006_項目追加調査'
```

```bash
tmux attach -t '007_項目追加調査'
```

```bash
tmux attach -t '008_teamMate_日常'
```

```bash
tmux attach -t '009_teamMate_調査'
```

```bash
tmux attach -t '011_AI駆動開発_単体テスト'
```

```bash
tmux attach -t '012_AI駆動開発_連結テスト'
```

```bash
tmux attach -t '015_ソース分析'
```

```bash
tmux attach -t '016_調査_単純再ラン'
```

```bash
tmux attach -t '017_調査_helix-feedback-loop-ForReference'
```

```bash
tmux attach -t '018_AI駆動開発_エージェント実装調査'
```

```bash
tmux attach -t '019_項目追加個別設計'
```

```bash
tmux attach -t '020_項目追加_対応一覧template作成'
```

```bash
tmux attach -t '021_項目追加_コンフルと資料管理'
```

```bash
tmux attach -t '022_playwright-tests'
```

```bash
tmux attach -t 'STD99999'
```

## 其他操作

```bash
tmux attach -d -t teamLeader
```
仅在需要断开其他客户端并接管时使用。

```bash
tmux list-panes -a -F '#{session_name} #{pane_current_path} #{pane_current_command}'
```

attach 不需要提前 cd。退出界面而保持运行：依次按 Ctrl+B、D。只有 Claude 已退出时，才回到原启动目录并执行 `claude --resume SESSION_ID --name NAME`（替换为正确的 ID 和名称）。若 tmux 会话不存在，才使用 `tmux new -s NAME`。截图不能证明 Claude 进程仍在运行；命令未在实际 VM 上执行验证。
