# KoineOS

Arch Linux derived distro, based on the idea of "koiné" (κοινή): the common language.

![fastfetch](branding/screenshot.png)

## Content

- `etc/`: `os-release` and `issue` with the identity
- `fastfetch/`: config and logo for fastfetch
- `branding/`: the PNG logo

## Installation

```
sudo cp etc/os-release /etc/os-release
sudo cp etc/issue /etc/issue
mkdir -p ~/.config/fastfetch
cp fastfetch/* ~/.config/fastfetch/
sudo cp branding/koineos-logo.png /usr/share/pixmaps/
```

## Error report

https://github.com/ernest-cloud117/KoineOS/issues
