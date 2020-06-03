## New installation

https://www.atlassian.com/git/tutorials/dotfiles

```
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
git clone --bare git@github.com:maprohu/dotfiles.git $HOME/.cfg
config checkout
```

Add modified files
```
config add -u
```
