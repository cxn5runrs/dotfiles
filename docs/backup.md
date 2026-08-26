# Backup

This repo tracks my dotfiles using a bare Git repository, as described in
[Atlassian's dotfiles tutorial](https://www.atlassian.com/git/tutorials/dotfiles).

## Setup

```bash
git init --bare $HOME/.cfg
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
config config status.showUntrackedFiles no
config remote add origin git@github.com:grace-nakamura/dotfiles.git
```

## Usage

```bash
config status
config add .bashrc
config commit -m "Update bashrc"
config push
```

On a new machine, clone and checkout:

```bash
git clone --separate-git-dir=$HOME/.cfg git@github.com:grace-nakamura/dotfiles.git $HOME/dotfiles
```

Then copy files as needed.
