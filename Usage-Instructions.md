Putting instructions here as we don't want the README file in our actual home folder.

To use:
1. Add the following alias to your .bashrc/.zshrc etc:
```alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'```
1. Avoid recursion:
```echo ".cfg" >> .gitignore```
1. Clone bare repo into .cfg folder: ```git clone --bare git@github.com:ChrisWeiss/dotfiles.git $HOME/.cfg```
1. Remove any .dotfiles from current $HOME
1. Ensure config command is aliased: ```alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'```

1. Populate the dotfiles: ```config checkout```
1. Set flag to not show all the extra stuff in your $HOME: ```config config --local status.showUntrackedFiles no```
1. Install NeoVim: ```curl https://raw.githubusercontent.com/Shougo/neobundle.vim/master/bin/install.sh > install.sh && sh ./install.sh```