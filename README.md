# My dotfiles

This directory contains the dotfiles for my system

## Requirements

Ensure you have the following installed on your system

### Git

```
pacman -S git
```

### Stow

```
pacman -S stow
```

## Installation

First, check out the dotfiles repo in your $HOME directory using git

```
git clone https://github.com/Tomsonfour/dotfiles.git
cd dotfiles
```

then use GNU stow to create symlinks

```
stow .
```

run 

```
sh ./check&install_deps.sh
```
for installing all programs and to configure zsh shell

## NOTE !!! 
if something is not working check 'to_install' file and ensure every thing were isnstalled correctly

## VS Code

Settings live in the `vscode` package (Code - OSS on Arch).

Linux:

```
stow -t ~ vscode
xargs -n1 code --install-extension < vscode/extensions.txt
```

Windows (PowerShell, official VS Code):

```
Copy-Item "vscode\.config\Code - OSS\User\settings.json" "$env:APPDATA\Code\User\settings.json"
Get-Content vscode\extensions.txt | ForEach-Object { code --install-extension $_ }
```
