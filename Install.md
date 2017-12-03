Welcome to the dotfiles wiki!

```
git clone --separate-git-dir="${HOME}/.dotfiles" "https://github.com/marjacob/dotfiles" "${HOME}/.dotfiles-install"
git --git-dir="${HOME}/.dotfiles" --work-tree="${HOME}" config --local status.showUntrackedFiles no
# TODO: Move files to `${HOME}`
rm -r "${HOME}/.dotfiles-install"
```