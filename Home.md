# Starting from scratch

    git init --bare $HOME/.dotfiles
    alias config='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
    config config --local status.showUntrackedFiles no
    echo "alias config='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'" >> $HOME/.bashrc

# Install dotfiles to a new system
Create a bare checkout

    git clone --bare <git-repo-url> $HOME/.dotfiles

Set up the alias

    alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'

Checkout

    config checkout

If failing, remove the existing files and try again.

Finally, stop tracking untracked files.

    config config --local status.showUntrackedFiles no

