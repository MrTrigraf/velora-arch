# Velora Arch

> A universal Arch Linux desktop environment built on Hyprland (Lua), Quickshell, a custom theme system, and the Velora application set.

[![Russian](https://img.shields.io/badge/lang-Russian-lightgrey)](README.md) ![English](https://img.shields.io/badge/lang-English-1793d1)

![status](https://img.shields.io/badge/status-active-brightgreen) ![Hyprland](https://img.shields.io/badge/Hyprland-0.57-blue) ![Arch](https://img.shields.io/badge/Arch-Rolling-1793d1)

<!-- SYSTEM PARAMETERS -->
<h2 align="left">💻 System parameters</h2>

<table>
<tr>
<td valign="top" width="55%">

- **OS:** [**`Arch Linux`**](https://archlinux.org/)
- **WM:** [**`Hyprland`**](https://hyprland.org/) (Wayland, Lua API)
- **Bar / Popups / Notifications / Launcher:** [**`Quickshell`**](https://quickshell.org/)
- **Terminal:** [**`kitty`**](https://sw.kovidgoyal.net/kitty/)
- **App Launcher:** built-in Quickshell launcher (Apps and Files)
- **Lock / Idle:** [**`hyprlock`**](https://github.com/hyprwm/hyprlock) + [**`hypridle`**](https://github.com/hyprwm/hypridle)
- **Wallpaper:** [**`awww`**](https://github.com/LGFae/awww)
- **Shell:** [**`fish`**](https://fishshell.com/)
- **Themes:** `velora/appearance/theme.fish`, `theme.conf` files
- **Velora applications:** Folio, Omatunes, Omaview, Mnemora, Papers

</td>
<td valign="top" width="45%">

<img src="docs/screenshots/main.png" alt="main screenshot" />

</td>
</tr>
</table>

<!-- TABLE OF CONTENTS -->
<a name="Table-of-Contents"></a>

# 📚 Table of Contents

+ [Installation](#Installation)
  + [Install Arch Linux](#Install-Arch-Linux)
  + [SSH Key for GitHub](#SSH-Key-for-GitHub)
  + [Deploy Velora Arch](#Install-Hyprland-Config)
+ [About the System](#About-System)
  + [Architecture](#Architecture)
  + [Features](#Features)
  + [HotKeys](#HotKeys)
  + [Installed Packages](#Packages)
+ [Additional](#Additional)
  + [Mounting an Additional Disk](#Mount-Disk)
  + [Installing and Running Games](#Gaming)

---

<!-- ===================== INSTALLATION ===================== -->
<a name="Installation"></a>
<h2 align="center">⚡ Installation</h2>

<a name="Install-Arch-Linux"></a>
### 1. Install Arch Linux

Detailed instructions — [`docs/Arch_linux_install.en.md`](docs/Arch_linux_install.en.md).

**Short overview:**

- Disk partitioning (GPT): EFI (1G) + swap (≈ RAM) + btrfs
- Creating subvolumes `@` and `@home` on btrfs
- Base system installation: `base base-devel linux-zen ...`
- Locale, time, and network setup
- systemd-boot bootloader installation
- User creation with `wheel` group

> 💡 **Important:** on NVIDIA desktops, `nvidia-drm.modeset=1` must be added to the kernel parameters.

<a name="SSH-Key-for-GitHub"></a>
### 2. SSH Key Setup for GitHub

Instructions — [`docs/Setting_SSH_key.en.md`](docs/Setting_SSH_key.en.md).

**TL;DR:**

```bash
ssh-keygen -t ed25519 -C "your_comment"
cat ~/.ssh/id_ed25519.pub   # copy the output
```

→ Add the key at [GitHub Settings → SSH keys](https://github.com/settings/keys).

Verify:

```bash
ssh -T git@github.com
```

Configure git (use a **private no-reply email**):

```bash
git config --global user.name "Your Name"
git config --global user.email "12345678+github@users.noreply.github.com"
```

<a name="Install-Hyprland-Config"></a>
### 3. Deploy Velora Arch

```bash
# Clone the repository into ~/.config/hypr (including the hyprland.lua entry point)
git clone https://github.com/MrTrigraf/velora-arch.git ~/.config/hypr

# Run the Velora bootstrap (as a regular user, NOT via sudo)
cd ~/.config/hypr
./velora_bootstrap.sh
```

> If you have an SSH key set up for GitHub, you can use `git@github.com:MrTrigraf/velora-arch.git` instead of the HTTPS URL.

`velora_bootstrap.sh` installs packages, installs Folio, Omatunes, Omaview, and Mnemora from GitHub releases, configures MIME associations, symlinks, themes, and system services. The root `bootstrap.sh` belongs to v1 (`kanagawa-paper/`) and is not used by Velora.

After completion — exit the TTY (`exit`) and log in again on tty1. Fish will automatically launch Hyprland via `exec start-hyprland`.

[⬆ Back to the Top](#Table-of-Contents)

---

<!-- ===================== ABOUT SYSTEM ===================== -->
<a name="About-System"></a>
<h2 align="center">⚙️ About the System</h2>

<a name="Architecture"></a>
<h3 align="center">🏗️ Architecture</h3>

- `hyprland.lua` — Hyprland entry point that loads `velora/hypr/hyprland.lua`
- `velora_bootstrap.sh` — package installation, Velora apps, MIME, and symlinks
- `velora/hypr/` — Hyprland modules: `keybindings.lua`, `windowrules.lua`, `visual.lua`, `theme.lua`, `monitors.lua`, `env.lua`, `misc.lua`, `layerrules.lua`
- `velora/quickshell/` — bar, popups, Control Center, launchers, notifications, monitor manager, themes (QML, Qt 6)
- `velora/appearance/` — `theme` script, theme generators, `fontconfig`, GTK, Qt, cursors, dconf
- `velora/themes/` — themes `kanagawa-paper`, `nord`, `tokyo-night`
- `velora/fish/`, `velora/kitty/`, `velora/starship/`, `velora/fastfetch/`, `velora/btop/`, `velora/hypridle/`, `velora/hyprlock/`, `velora/udiskie/`, `velora/gamemode/`, `velora/folio/`, `velora/mnemora/`, `velora/system-watchers/` — component configs
- `kanagawa-paper/` — v1 environment kept for rollback

[⬆ Back to the Top](#Table-of-Contents)

<a name="Features"></a>
<h3 align="center">🚀 Features</h3>

- Hyprland 0.57 on the Lua API, Wayland without an X server.
- Bar, popups, Control Center, app and file launcher, notifications, calendar, wallpapers and themes on Quickshell.
- Custom theme system: `theme.conf` in kitty format, `##` metadata, `theme` command (`list`, `set`, `current`, `check`), transactional `theme set` with rollback and `flock`.
- Monitor management: modes, scaling, rotation, positions, disable/enable, Layout map, brightness (`brightnessctl` and `ddcutil`), night mode `hyprsunset`.
- Notifications with groups, history, DnD, and battery low warnings.
- Hardware-driven installation: battery, backlight, Bluetooth, and GPU environment variables are detected automatically.
- Velora applications from GitHub releases: Folio (files), Omatunes (music), Omaview (images and video), Mnemora (Markdown), Papers (PDF).
- Default MIME associations: folders — Folio, music — Omatunes, images and video — Omaview, Markdown — Mnemora, PDF — Papers.

[⬆ Back to the Top](#Table-of-Contents)

<a name="HotKeys"></a>
<h3 align="center">⌨️ HotKeys</h3>

- **Terminal (kitty)** — `super + return`
- **kitty with nvim** — `super + n`
- **Folio (file manager)** — `super + e`
- **Firefox** — `super + b`
- **Quickshell app launcher** — `super + r`
- **Wallpaper and theme window** — `super + t`
- **Control Center** — `super + c`
- **Lock-screen (hyprlock)** — `super + shift + l`
- **Reload Quickshell** — `super + ctrl + r`
- **Omatunes** — `super + shift + p`
- **Mnemora (notes)** — `super + shift + m`
- **Close window** — `super + q`
- **Toggle float** — `super + v`
- **Fullscreen** — `super + f`
- **Pseudo tile** — `super + p`
- **togglesplit (dwindle)** — `super + shift + j`
- **Exit Hyprland** — `super + shift + r`
- **Window focus (vim-style)** — `super + h / j / k / l`
- **Switch workspace** — `super + 1..5`, and `6..0` with a second monitor
- **Move window to workspace** — `super + shift + 1..5`, and `6..0` with a second monitor
- **Special workspace `magic`** — `super + s` / `super + shift + s`
- **Scroll through workspaces** — `super + wheel`
- **Window drag / resize** — `super + lmb / rmb`
- **Screenshot → clipboard** — `print`
- **Screenshot → file** — `shift + print`

Full list — in `~/.config/hypr/velora/hypr/keybindings.lua`.

[⬆ Back to the Top](#Table-of-Contents)

<a name="Packages"></a>
<h3 align="center">📦 Installed Packages</h3>

<details>
<summary><b>📦 Pacman — core</b></summary>

**Hyprland and infrastructure:**
`hyprland` · `hyprlock` · `hyprshot` · `hypridle` · `polkit` · `hyprpolkitagent` · `xdg-desktop-portal-hyprland` · `xdg-desktop-portal-gtk` · `xorg-xwayland` · `qt5-wayland` · `qt6-wayland` · `qt5ct` · `qt6ct` · `lua` · `awww` · `quickshell` · `hyprsunset`

**Fonts:** `noto-fonts` · `noto-fonts-cjk` · `noto-fonts-emoji` · `ttf-jetbrains-mono` · `ttf-nerd-fonts-symbols` · `ttf-nerd-fonts-symbols-common` · `ttf-liberation` · `ttf-dejavu` · `adwaita-fonts` · `gsfonts` · `xorg-fonts-misc`

**Audio:** `pipewire` · `pipewire-pulse` · `pipewire-jack` · `wireplumber` · `pavucontrol` · `playerctl` · `opus` · `alsa-lib`

**Shell and utilities:** `fish` · `starship` · `lsd` · `less` · `fastfetch` · `btop` · `wl-clipboard` · `curl` · `jq` · `desktop-file-utils` · `xdg-utils` · `gtk-update-icon-cache` · `xdg-terminal-exec`

**Applications:** `firefox` · `telegram-desktop` · `obsidian` · `papers` · `file-roller` · `impression` · `qbittorrent` · `qt6-multimedia` · `gvfs` · `xdg-user-dirs`

**Theming:** `papirus-icon-theme` · `adw-gtk-theme`

**Network and services:** `nm-connection-editor` · `networkmanager-openvpn` · `udiskie` · `sound-theme-freedesktop` · `libnotify`

**Hardware modules:** `upower`, `power-profiles-daemon` (battery); `brightnessctl` (backlight); `ddcutil`, `i2c-tools` (always); `bluez`, `bluez-utils`, `blueman` (Bluetooth)

</details>

<details>
<summary><b>🌐 AUR — via <code>yay-bin</code></b></summary>

- `vesktop-bin` — Discord client on Electron with patches
- `ttf-material-symbols-variable-git` — Material Symbols (variable FILL/weight)
- `xcursor-pro-hyprcursor` — cursor theme for hyprcursor
- `papirus-folders-git` — colored folders for Papirus-Dark

</details>

<details>
<summary><b>📦 Velora packages from GitHub releases</b></summary>

- `folio-velora` — Folio file manager
- `omatunes-velora` — Omatunes music player
- `omaview-velora` — Omaview image and video viewer
- `mnemora` — Mnemora Markdown notes
- `papers` — PDF viewer

</details>

[⬆ Back to the Top](#Table-of-Contents)

---

<!-- ===================== ADDITIONAL ===================== -->
<a name="Additional"></a>
<h2 align="center">🧩 Additional</h2>

<a name="Mount-Disk"></a>
### 💽 Mounting an Additional Disk

Attaching a separate SSD (e.g. for games) with auto-mount via `/etc/fstab`,
strictly by UUID. The guide covers choosing between `ext4` and `btrfs` and
verifying the config before rebooting.

Full guide — [`docs/Mount_disk.en.md`](docs/Mount_disk.en.md).

[⬆ Back to the Top](#Table-of-Contents)

<a name="Gaming"></a>
### 🎮 Installing and Running Games

The gaming stack in three stages: Steam + Proton, Lutris + Heroic (Epic / GOG),
MangoHud. Covers all hardware configurations (NVIDIA / AMD / Intel).

Full guide — [`docs/Gaming_setup.en.md`](docs/Gaming_setup.en.md).

[⬆ Back to the Top](#Table-of-Contents)
