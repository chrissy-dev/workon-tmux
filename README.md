# workon-tmux

> Personal tool. Built for my own workflow — sharing in case it's useful to anyone else.

Minimal tmux-based project launcher. Pick a project with fzf, get a tmux session with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and [lazygit](https://github.com/jesseduffield/lazygit) side by side.

```
┌──────────────────┬──────────────────┐
│                  │                  │
│     claude       │     lazygit      │
│                  │                  │
└──────────────────┴──────────────────┘
```

- Reattaches to existing sessions without recreating the layout
- Kill sessions from the same picker with ctrl-d

## Requirements

- tmux
- fzf
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [lazygit](https://github.com/jesseduffield/lazygit)

## Install

```bash
git clone https://github.com/chrissy-dev/workon-tmux ~/Projects/workon-tmux
ln -s ~/Projects/workon-tmux/workon /usr/local/bin/workon
```

## Configure

```bash
mkdir -p ~/.config/workon
cp ~/Projects/workon-tmux/projects.txt.example ~/.config/workon/projects.txt
```

Edit `~/.config/workon/projects.txt` with your projects, one path per line:

```
# comments are supported
~/Projects/my-app
~/Projects/dotfiles
```

The session name is derived from the directory basename.

## Usage

```bash
workon
```

Run from your terminal (outside tmux). Pick a project to open, or select an active session to kill it.
