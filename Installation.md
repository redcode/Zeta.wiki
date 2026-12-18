### <sub><img src="https://zxe.io/software/Zeta/assets/images/debian-icon.svg" height="24" width="20"></sub> Debian, <sub><img src="https://zxe.io/software/Zeta/assets/images/ubuntu-icon.svg" height="24" width="25"></sub> Ubuntu and other Debian-based Linux distributions

First, add the `zxe` repository and update the package index:

```shell
curl -L https://zxe.io/scripts/add-zxe-apt-repo.sh | sudo sh
sudo apt update
```

Then install the package:

```shell
sudo apt install libzeta-dev
```

### <sub><img src="https://zxe.io/software/Zeta/assets/images/gentoo-icon.svg" height="24" width="24"></sub> Gentoo

First, add and sync the [`zxe`](https://github.com/redcode/zxe-gentoo-overlay) overlay:

```shell
eselect repository add zxe git https://github.com/redcode/zxe-gentoo-overlay.git
emaint sync --repo zxe
```

Then install the library:

```shell
emerge dev-libs/zeta
```

### <sub><img src="https://zxe.io/software/Zeta/assets/images/homebrew-icon.svg" height="24" width="16"></sub> Homebrew

```shell
brew trust redcode/zxe
brew install redcode/zxe/zeta
```
