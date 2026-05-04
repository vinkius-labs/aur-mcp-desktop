# MCP Desktop — AUR Package

Arch Linux (AUR) package for [MCP Desktop](https://github.com/vinkius-labs/mcp-desktop).

## Install via AUR helper

```bash
yay -S mcp-desktop-bin
# or
paru -S mcp-desktop-bin
```

## Manual install

```bash
git clone https://aur.archlinux.org/mcp-desktop-bin.git
cd mcp-desktop-bin
makepkg -si
```

## Publishing to AUR

To push this package to the AUR:

```bash
# Clone the AUR repo (first time)
git clone ssh://aur@aur.archlinux.org/mcp-desktop-bin.git aur-publish
cd aur-publish

# Copy files
cp ../PKGBUILD .
cp ../.SRCINFO .

# Commit and push
git add PKGBUILD .SRCINFO
git commit -m "Initial upload: mcp-desktop-bin 0.1.0"
git push
```

> **Note:** Requires an AUR account with SSH key configured at https://aur.archlinux.org
