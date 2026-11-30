# tmux 全会话恢复命令（2026-11-30）

依据 `tmux ls` 截图，共 16 个现存会话。编号使用唯一名称前缀，无需输入完整名称。先确认当前列表：

```bash
tmux ls
```

## 逐个恢复

以下命令按需选择，每个终端执行一条；若在同一个终端操作，先按 Ctrl+B 再按 D 离开当前会话。

```bash
tmux attach -t teamLeader
```

```bash
tmux attach -t 006
```

```bash
tmux attach -t 007
```

```bash
tmux attach -t 008
```

```bash
tmux attach -t 009
```

```bash
tmux attach -t 011
```

```bash
tmux attach -t 012
```

```bash
tmux attach -t 015
```

```bash
tmux attach -t 016
```

```bash
tmux attach -t 017
```

```bash
tmux attach -t 018
```

```bash
tmux attach -t 019
```

```bash
tmux attach -t 020
```

```bash
tmux attach -t 021
```

```bash
tmux attach -t 022
```

```bash
tmux attach -t STD99999
```

## 补充命令

```bash
tmux attach -d -t teamLeader
```
仅在需要断开其他客户端并接管时使用。

```bash
tmux list-panes -a -F '#{session_name} #{pane_current_path} #{pane_current_command}'
```

attach 不需要提前 cd。只有 Claude 已退出时，才回到原启动目录并执行 `claude --resume SESSION_ID --name NAME`（替换为正确的 ID 和名称）。若 tmux 会话不存在，才使用 `tmux new -s NAME`。截图不能证明 Claude 进程仍在运行；命令未在实际 VM 上执行验证。若当前名称前缀不再唯一，使用 `tmux ls` 中的完整名称。
