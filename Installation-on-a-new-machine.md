## Initialize the git repo
```bash
cd ~
git init
git remote add origin git@github.com:krady21/dotfiles.git
git fetch
git checkout -f master
git submodule update --init --recursive
```

## Restore the gnome terminal theme
```bash
dconf load /org/gnome/terminal/legacy/profiles:/:412ef33e-b195-4f7e-b843-4aabf5a88ea4/ < ~/.config/misc/paper_theme_profile.dconf
```