```bash
cd ~
git init
git remote add origin git@github.com:krady21/dotfiles.git
git fetch
git checkout -f master
git submodule update --init --recursive
```