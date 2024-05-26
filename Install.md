# xcode tools

This is required by most command line tools, so we'll need this first

```sh
xcode-select --install
```

# Github

## generate key

[instructions here](https://help.github.com/en/enterprise/2.19/user/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
**commands as of Jul 2021**

```sh
ssh-keygen -t ed25519 "adamhalldesigns@gmail.com"

eval "$(ssh-agent -s)"
touch ~/.ssh/config
```

update `~/.ssh/config`

```sh
Host *
AddKeysToAgent yes
UseKeychain yes
IdentityFile ~/.ssh/id_ed25519

ssh-add -K ~/.ssh/id_ed25519
```

## upload key

[instructions here](https://help.github.com/en/enterprise/2.19/user/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)

```sh
pbcopy < ~/.ssh/id_rsa.pub
```

upload to github

# Fonts

grab the archive from https://github.com/ToxicFrog/Ligaturizer/releases/latest. If needed there is also [font patcher](https://github.com/ryanoasis/nerd-fonts#font-patcher).

## font patching

1. download the font and install (as a user, not to root) this puts fonts in `~/Library/Fonts`
1. download the [font patcher archive](https://github.com/ryanoasis/nerd-fonts/releases/latest/download/FontPatcher.zip)
1. `brew install fontforge`
1.
```sh
cd ~/Downloads/FontPatcher
fontforge --script ./font-patcher --complete ~/Library/Fonts/SF-Mono-Regular.otf
```
