# Day 01 — How to identify a Linux distro and check for updates

## The 4 commands

| Command | What it tells you |
|---|---|
| `lsb_release -a` | Distro name, version, codename (e.g., Ubuntu 24.04 LTS, noble) |
| `cat /etc/os-release` | Same info in a parseable format (used by scripts) |
| `uname -r` | Linux kernel version (e.g., 6.18.x) — separate from the distro |
| `apt list --upgradable` | Packages with newer versions available (security or otherwise) |

## My system today

- **Distro:** Ubuntu 24.04.4 LTS (Noble Numbat)
- **Kernel:** 6.18.33.1-microsoft-standard-WSL2 (WSL2 environment)
- **Family:** Debian (so package manager = `apt`)

## How to actually apply updates

```bash
sudo apt update              # refresh the package catalog
sudo apt upgrade -y          # install newer versions of installed packages
sudo apt list --upgradable   # what's still upgradable after

Why this matters

A DevOps engineer SSH'ing into an unfamiliar server runs cat /etc/os-release and uname -r within the first 10 seconds — to know which package manager to use (apt vs dnf vs apk) and whether the kernel is recent enough to support certain features (e.g., cgroups v2).

## Step 3 — Save and exit vim

1. Press **`Esc`** (exits Insert mode → back to Normal mode)
2. Type **`:wq`** and press Enter (`:` enters command mode, `w` write, `q` quit)

## Step 4 — Verify

```bash
ls -la day-01-distro-check.md
cat day-01-distro-check.md | head -20

You should see the file exists and contains your content.

---
