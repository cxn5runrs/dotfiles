# Troubleshooting

## Stow doesn't create symlinks

- Ensure target directory exists: `mkdir -p ~/.config`
- Run with `-v` to see what stow plans: `stow -v -t ~ */`
- Don't include `.git/` in the stow directory.

## Symlink points to wrong location

- Check with `readlink -f ~/.zshrc`
- Re-stow after moving the repo: `stow --restow -t ~ */`

## Permissions

- Config files should be readable only by user:
  `chmod 600 ~/.ssh/config`
- Avoid storing executable bit on plain configs.

## Reminder

- Always backup before running install:
  `cp -r ~/.config ~/.config.bak`
