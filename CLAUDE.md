# CLAUDE.md

Minimal tmux-based project launcher. Two bash scripts, no dependencies beyond tmux, fzf, Claude Code, and lazygit.

## Structure

- `workon` — single script. Reads `~/.config/workon/projects.txt`, presents an fzf picker, then creates or reattaches a tmux session with claude (left) + lazygit (right) layout
- `projects.txt.example` — sample config file

## Config

User project list lives at `~/.config/workon/projects.txt` (not in repo). One path per line; `#` lines are comments. Session name is derived from the directory basename.

## Dev notes

- Both scripts use `bash` with `set -euo pipefail`
- Install by symlinking `workon` anywhere on `$PATH`
- Session names must match project names exactly (tmux `=` prefix for exact match)
