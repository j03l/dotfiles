# Install Scripts

Numbered for execution order. All idempotent — safe to run repeatedly. Each sources `lib/platform.sh` and either branches per OS or self-skips on the platform it doesn't apply to.

The `run` orchestrator executes every **executable** file here in sorted order, so non-executable files (`macos.Brewfile`, this README) are skipped. Use `./run <filter>` to run a subset.

| Script | OS | What it installs |
|--------|----|------------------|
| `00-paru` | Linux | paru AUR helper |
| `01-brew` | macOS | Homebrew + everything in `macos.Brewfile` |
| `10-zsh` | both | zsh, plugins, oh-my-zsh (paru + system dirs / brew + curl installer), pkgfile database timer on Linux; sets default shell |
| `20-neovim` | both | neovim, luarocks, tree-sitter |
| `30-tmux` | both | tmux + TPM + all `@plugin`s from tmux.conf (installed into the repo's gitignored `env/.config/tmux/plugins/`, so it works before `deploy` links `~/.config/tmux`) |
| `40-terminals` | both | ghostty + kitty |
| `45-desktop` | Linux | KDE or GNOME integration per `~/.dotfiles-desktop` (askpass, dialog tool, keyring, SSH agent, GNOME gsettings) + wl-clipboard, libsecret, libnotify, Cascadia Mono NF, fd, gh |
| `50-rust` | both | rustup, stylua, claude-tmux (brew rustup is keg-only — added to PATH) |
| `60-node` | both | node (paru nodejs/npm; brew node, or defers to existing nvm) |
| `65-bun` | both | bun (bun.sh installer) |
| `70-go` | both | go |
| `80-python` | both | uv |
| `90-dev-tools` | both | fzf, ripgrep, btop, eza, expect, lazygit, glow, jq; bws (paru / official installer); docker is Linux-only |
| `91-rclone` | Linux | rclone + FUSE for iCloud/OneDrive mounts, bc (used by `onedrive-precache.sh`, which is no longer enabled by default); enables the OneDrive user-folder bisync timer |
| `95-hscroll-volume` | Linux | evdev horizontal-scroll-to-volume systemd service |
| `96-macos-defaults` | macOS | Finder/Dock/Safari/key-repeat defaults |
| `97-kfrgb` | Linux | RGB: liquidctl + OpenRGB; kfrgb deps (i2c-tools, yad, lshw) and the root-owned `kfrgb-retry` wrapper (kfrgb itself is installed by hand — see `system/README.md`) |
| `98-arc-b580` | Linux | udev rule keeping the Intel Arc B580's HDMI/DP audio function out of D3cold: resuming it on monitor power-on spams PCIe AER errors and has coincided with Plasma losing its output (see `system/README.md`) |
| `macos.Brewfile` | macOS | package list consumed by `01-brew` (not executable, not run directly) |

Package installs go through `pkg_install` (paru on Linux, `brew` on macOS) where formula names match; scripts branch explicitly where they differ.

Remotes hold credentials, so they are **not** in dotfiles. After the first
deploy, run `rclone config` to add the `onedrive`, `icloud`, and `obsidian`
remotes, then re-run `./run rclone` to enable any mounts that were skipped. To put
`~/Documents` and the other user folders in OneDrive, run `onedrive-link-userdirs`
once (see `bin/README.md`).

## Examples

```bash
# Run everything
../run

# Run only rust installer
../run rust

# Preview without executing
../run --dry
```
