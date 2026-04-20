# Dotfiles (chezmoi)

## Requirements

* git
* chezmoi

## Install

Install chezmoi:

```bash
sh -c "$(curl -fsLS get.chezmoi.io)"
```

## Setup

Initialize repository:

```bash
chezmoi init https://github.com/MityA32/dotfiles.git
```

Apply configuration:

```bash
chezmoi apply
```

## Update

```bash
chezmoi update
```

## Edit files

```bash
chezmoi edit ~/.zshrc
chezmoi apply
```

## Notes

* Do not store sensitive data in plain text
* Use encryption if needed
