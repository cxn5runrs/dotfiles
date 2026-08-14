# dotfiles

Personal configuration files managed with GNU Stow.

## Structure

- `bash/` – Bash aliases and prompt
- `git/` – Git config and ignore
- `vim/` – Vim settings
- `tmux/` – Tmux config

## Setup

```bash
stow bash git vim tmux
```

## Notes

- Uses `~/.bashrc` as the main entry point.
- Add new packages with `stow <name>`.
