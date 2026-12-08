# `update-antigravity-ide`

A distro-agnostic, zero-`sudo` updater and installer for **Google Antigravity IDE (2.x)** on Linux (`x86_64` and `arm64`).

## Why This Exists

Google's legacy APT and RPM repositories only served Antigravity `1.x` (ending at `1.23.2`). Modern **Antigravity IDE 2.x** builds for Linux are distributed exclusively as `.tar.gz` tarballs, meaning system updates (`dnf update`, `apt upgrade`, `pacman -Syu`, etc.) do not update the IDE.

This script automates checking, backing up, verifying, and atomically updating Antigravity IDE following XDG Base Directory best practices — without requiring root privileges.

## Compatibility

- **OS:** Any Linux distribution with `glibc >= 2.28` and `glibcxx >= 3.4.25` (Fedora, Ubuntu, Debian, Arch, openSUSE, RHEL, Pop!_OS, etc.)
- **Architecture:** `x86_64` (`linux-x64`) and `aarch64`/`arm64` (`linux-arm`)
- **Dependencies:** `bash` (4+), `curl`, `python3`, `tar`, `gzip` (optional: `pgrep`, `update-desktop-database`)

## Features

- **Zero-`sudo` user-space install:** Installs cleanly under `~/.local/opt/antigravity-ide` and symlinks `antigravity-ide` and `agy-ide` into `~/.local/bin`.
- **Automatic user-data backup:** Snapshots `~/.config/Antigravity IDE`, `~/.antigravity-ide`, and `~/.gemini/antigravity-ide` before every update (uses instant Copy-on-Write reflinks on Btrfs/XFS and falls back transparently to standard copies on ext4/other filesystems).
- **Safe & atomic updates:** Refuses to run while Antigravity IDE is open, validates tarball integrity (`gzip -t`), extracts to a staging directory, and swaps atomically while preserving the previous version at `~/.local/opt/antigravity-ide.prev`.
- **Desktop integration:** Generates a FreeDesktop-compliant `~/.local/share/applications/antigravity-ide.desktop` entry and installs bash completions.
- **Local tarball support:** Can also install directly from a manually downloaded `.tar.gz` archive.

## Installation

```bash
install -Dm755 update-antigravity-ide ~/.local/bin/update-antigravity-ide
```

Ensure `~/.local/bin` is on your `PATH` (add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` or `~/.zshrc` if needed).

## Usage

```bash
# Check installed vs latest official version (no changes made)
update-antigravity-ide --check

# Update to the latest official release (or install if not yet installed)
update-antigravity-ide

# Reinstall even if already on the latest version
update-antigravity-ide --force

# Install or update from a locally downloaded tarball
update-antigravity-ide --from-tarball ~/Downloads/"Antigravity IDE.tar.gz"
```

### Chaining With System Updates

You can run it right after your distro's package manager update:

```bash
# Fedora / RHEL
sudo dnf update && update-antigravity-ide

# Debian / Ubuntu
sudo apt update && sudo apt upgrade && update-antigravity-ide

# Arch Linux
sudo pacman -Syu && update-antigravity-ide
```

## Paths Used

| Purpose | Path |
| :--- | :--- |
| Installation directory | `~/.local/opt/antigravity-ide` |
| Previous version (rollback) | `~/.local/opt/antigravity-ide.prev` |
| CLI symlinks | `~/.local/bin/antigravity-ide`, `~/.local/bin/agy-ide` |
| Desktop launcher | `~/.local/share/applications/antigravity-ide.desktop` |
| Bash completion | `~/.local/share/bash-completion/completions/antigravity-ide` |
| User-data backups | `~/.local/share/antigravity-ide-backups/backup-<timestamp>/` |

## Rollback

If a new release ever causes issues, close Antigravity IDE and restore the previous binary immediately:

```bash
rm -rf ~/.local/opt/antigravity-ide && mv ~/.local/opt/antigravity-ide.prev ~/.local/opt/antigravity-ide
```

Your timestamped user-data backups are kept in `~/.local/share/antigravity-ide-backups/`.
