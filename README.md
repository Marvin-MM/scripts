# Scripts

A curated collection of utility and automation scripts for Linux systems, developer tooling, and everyday workflows.

Each script lives in its own directory named after the tool and its target platform:

- `-all` — Works across Linux distributions (distro-agnostic, standard XDG/POSIX tooling)
- `-fedora` — Fedora-specific (e.g., relies on `dnf`, RPM, or Fedora-specific configs)

---

## Available Scripts

| Directory | Platform | Description |
| :--- | :--- | :--- |
| [`update-antigravity-ide-all/`](./update-antigravity-ide-all/) | All Linux distros (`x86_64`, `arm64`) | Safely installs and updates standalone **Google Antigravity IDE (2.x)** in user space without `sudo`, with automatic user-data backups, integrity verification, atomic swaps, and rollback support. |

---

## Script Details

### [`update-antigravity-ide`](./update-antigravity-ide-all/)

Google distributes **Antigravity IDE 2.x** for Linux only as `.tar.gz` archives (the legacy APT and RPM repositories stopped at `1.23.2`), so system package managers such as `dnf`, `apt`, or `pacman` do not update it automatically.

`update-antigravity-ide` fills that gap across all Linux distributions:

- Checks the official Google Antigravity download page for the latest Linux (`x64` / `arm64`) release and compares it with your installed version.
- Refuses to overwrite an active session if Antigravity IDE is currently running.
- Backs up your IDE settings, extensions, and agent data before making changes (using Copy-on-Write reflinks automatically on Btrfs/XFS).
- Verifies archive integrity (`gzip -t`), extracts to a staging directory, and atomically swaps `~/.local/opt/antigravity-ide` while keeping the prior install at `~/.local/opt/antigravity-ide.prev` for easy rollback.
- Manages CLI launchers (`antigravity-ide`, `agy-ide`), bash completion, and the FreeDesktop `.desktop` entry — all in user space with no `sudo` required.

See [`update-antigravity-ide-all/README.md`](./update-antigravity-ide-all/README.md) for full installation, usage, and rollback instructions.

---

## Quick Start

```bash
git clone https://github.com/Marvin-MM/scripts.git
cd scripts

# Example: install update-antigravity-ide
install -Dm755 update-antigravity-ide-all/update-antigravity-ide ~/.local/bin/update-antigravity-ide
update-antigravity-ide --check
```

Make sure `~/.local/bin` is in your `PATH`.
