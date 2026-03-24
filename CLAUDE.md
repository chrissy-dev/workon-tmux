# CLAUDE.md

Minimal tmux-based project launcher. Two bash scripts, no dependencies beyond tmux, fzf, Claude Code, and lazygit.

## Structure

- `workon` — main entry point. Reads `~/.config/workon/projects.txt`, presents an fzf picker, delegates to `tmux-project`
- `tmux-project` — creates or reattaches a tmux session with claude (left) + lazygit (right) layout
- `projects.txt.example` — sample config file

## Config

User project list lives at `~/.config/workon/projects.txt` (not in repo). Format: `name|~/path`.

## Dev notes

- Both scripts use `bash` with `set -euo pipefail`
- `workon` resolves its own symlink to find `tmux-project` relative to itself
- Session names must match project names exactly (tmux `=` prefix for exact match)
