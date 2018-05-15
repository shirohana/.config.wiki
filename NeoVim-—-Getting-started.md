### Install NeoVim
```sh
brew install neovim
```

### Setup environment
```sh
ln -s $(realpath ./config/nvim) $(realpath ~/.config/nvim)
make bootstrap
```

### _(optional)_ Enable markdown preview with GitHub
```sh
brew install grip
```

Create new token with **NO** permission from GitHub [personal access tokens page][github_token] then:
```sh
export GITHUB_AUTH=YOUR_TOKEN
```

### _(optional)_ Integration with
- Node.js: `npm install -g neovim`
- Ruby: `gem install neovim`
- python2: `pip install neovim`
- python3: `pip3 install neovim`

[github_token]: https://github.com/settings/tokens