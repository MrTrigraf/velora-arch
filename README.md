# Velora Arch

> Универсальное графическое окружение на Arch Linux: Hyprland (Lua), Quickshell, собственный механизм тем и набор приложений Velora.

![Russian](https://img.shields.io/badge/lang-Russian-1793d1) [![English](https://img.shields.io/badge/lang-English-lightgrey)](README.en.md)

![status](https://img.shields.io/badge/status-active-brightgreen) ![Hyprland](https://img.shields.io/badge/Hyprland-0.57-blue) ![Arch](https://img.shields.io/badge/Arch-Rolling-1793d1)

<!-- SYSTEM PARAMETERS -->
<h2 align="left">💻 Параметры системы</h2>

<table>
<tr>
<td valign="top" width="55%">

- **OS:** [**`Arch Linux`**](https://archlinux.org/)
- **WM:** [**`Hyprland`**](https://hyprland.org/) (Wayland, Lua API)
- **Bar / Popups / Notifications / Launcher:** [**`Quickshell`**](https://quickshell.org/)
- **Terminal:** [**`kitty`**](https://sw.kovidgoyal.net/kitty/)
- **App Launcher:** встроенный лаунчер Quickshell (Apps и Files)
- **Lock / Idle:** [**`hyprlock`**](https://github.com/hyprwm/hyprlock) + [**`hypridle`**](https://github.com/hyprwm/hypridle)
- **Wallpaper:** [**`awww`**](https://github.com/LGFae/awww)
- **Shell:** [**`fish`**](https://fishshell.com/)
- **Темы:** `velora/appearance/theme.fish`, файлы `theme.conf`
- **Приложения Velora:** Folio, Omatunes, Omaview, Mnemora, Papers

</td>
<td valign="top" width="45%">

<img src="docs/screenshots/main.png" alt="main screenshot" />

</td>
</tr>
</table>

<!-- TABLE OF CONTENTS -->
<a name="Table-of-Contents"></a>

# 📚 Содержание

+ [Установка](#Installation)
  + [Установка Arch Linux](#Install-Arch-Linux)
  + [SSH-ключ для GitHub](#SSH-Key-for-GitHub)
  + [Развёртывание Velora Arch](#Install-Hyprland-Config)
+ [О системе](#About-System)
  + [Архитектура](#Architecture)
  + [Возможности](#Features)
  + [Горячие клавиши](#HotKeys)
  + [Установленные пакеты](#Packages)
+ [Дополнительно](#Additional)
  + [Монтирование дополнительного диска](#Mount-Disk)
  + [Установка и запуск игр](#Gaming)

---

<!-- ===================== INSTALLATION ===================== -->
<a name="Installation"></a>
<h2 align="center">⚡ Установка</h2>

<a name="Install-Arch-Linux"></a>
### 1. Установка Arch Linux

Подробная инструкция — [`docs/Arch_linux_install.md`](docs/Arch_linux_install.md).

**Краткий порядок:**

- Разметка диска (GPT): EFI (1G) + swap (≈ RAM) + btrfs
- Создание subvolumes `@` и `@home` на btrfs
- Установка базовой системы: `base base-devel linux-zen ...`
- Настройка локалей, времени, сети
- Установка загрузчика systemd-boot
- Создание пользователя с правами `wheel`

> 💡 **Важно:** на десктопе с NVIDIA требуется добавить `nvidia-drm.modeset=1` в параметры ядра.

<a name="SSH-Key-for-GitHub"></a>
### 2. Настройка SSH-ключа для GitHub

Инструкция — [`docs/Setting_SSH_key.md`](docs/Setting_SSH_key.md).

**Сжато:**

```bash
ssh-keygen -t ed25519 -C "ваш_комментарий"
cat ~/.ssh/id_ed25519.pub   # скопировать вывод
```

→ Добавить ключ в [GitHub Settings → SSH keys](https://github.com/settings/keys).

Проверить:

```bash
ssh -T git@github.com
```

Настроить git (использовать **приватный no-reply email**):

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "12345678+github@users.noreply.github.com"
```

<a name="Install-Hyprland-Config"></a>
### 3. Развёртывание Velora Arch

```bash
# Клонировать репозиторий в ~/.config/hypr (включая точку входа hyprland.lua)
git clone https://github.com/MrTrigraf/velora-arch.git ~/.config/hypr

# Запустить bootstrap Velora (от обычного пользователя, НЕ через sudo)
cd ~/.config/hypr
./velora_bootstrap.sh
```

> Если у тебя настроен SSH-ключ для GitHub — можно использовать `git@github.com:MrTrigraf/velora-arch.git` вместо HTTPS-URL.

`velora_bootstrap.sh` ставит пакеты, ставит Folio, Omatunes, Omaview и Mnemora из GitHub releases, настраивает MIME, симлинки, темы и системные сервисы. Корневой `bootstrap.sh` относится к v1 (`kanagawa-paper/`) и для Velora не используется.

После завершения — выйти из TTY (`exit`) и заново войти в tty1. Fish автоматически запустит Hyprland через `exec start-hyprland`.

[⬆ Back to the Top](#Table-of-Contents)

---

<!-- ===================== ABOUT SYSTEM ===================== -->
<a name="About-System"></a>
<h2 align="center">⚙️ О системе</h2>

<a name="Architecture"></a>
<h3 align="center">🏗️ Архитектура</h3>

- `hyprland.lua` — точка входа Hyprland, подключает `velora/hypr/hyprland.lua`
- `velora_bootstrap.sh` — установка пакетов, приложений Velora, MIME и симлинков
- `velora/hypr/` — модули Hyprland: `keybindings.lua`, `windowrules.lua`, `visual.lua`, `theme.lua`, `monitors.lua`, `env.lua`, `misc.lua`, `layerrules.lua`
- `velora/quickshell/` — бар, попапы, Control Center, лаунчеры, уведомления, менеджер мониторов, темы (QML, Qt 6)
- `velora/appearance/` — скрипт `theme`, генераторы производных тем, `fontconfig`, GTK, Qt, курсоры, dconf
- `velora/themes/` — темы `kanagawa-paper`, `nord`, `tokyo-night`
- `velora/fish/`, `velora/kitty/`, `velora/starship/`, `velora/fastfetch/`, `velora/btop/`, `velora/hypridle/`, `velora/hyprlock/`, `velora/udiskie/`, `velora/gamemode/`, `velora/folio/`, `velora/mnemora/`, `velora/system-watchers/` — конфиги перечисленных компонентов
- `kanagawa-paper/` — окружение v1, оставлено для отката

[⬆ Back to the Top](#Table-of-Contents)

<a name="Features"></a>
<h3 align="center">🚀 Возможности</h3>

- Hyprland 0.57 на Lua API, Wayland без X-сервера.
- Бар, попапы, Control Center, лаунчер приложений и файлов, уведомления, календарь и обои/темы на Quickshell.
- Свой механизм тем: `theme.conf` в формате kitty, метаданные `##`, команда `theme` (`list`, `set`, `current`, `check`), транзакционный `theme set` с откатом и `flock`.
- Управление мониторами: режимы, масштаб, поворот, позиции, отключение и включение, карта Layout, яркость (`brightnessctl` и `ddcutil`), ночной режим `hyprsunset`.
- Уведомления с группами, историей, DnD и уведомлениями о разряде батареи.
- Универсальная установка по модулям железа: батарея, подсветка, Bluetooth, GPU-переменные определяются автоматически.
- Приложения Velora из GitHub releases: Folio (файлы), Omatunes (музыка), Omaview (картинки и видео), Mnemora (Markdown), Papers (PDF).
- MIME по умолчанию: папки — Folio, музыка — Omatunes, картинки и видео — Omaview, Markdown — Mnemora, PDF — Papers.

[⬆ Back to the Top](#Table-of-Contents)

<a name="HotKeys"></a>
<h3 align="center">⌨️ Горячие клавиши</h3>

- **Терминал (kitty)** — `super + return`
- **kitty с nvim** — `super + n`
- **Folio (файловый менеджер)** — `super + e`
- **Firefox** — `super + b`
- **Лаунчер приложений Quickshell** — `super + r`
- **Окно обоев и тем** — `super + t`
- **Control Center** — `super + c`
- **Lock-screen (hyprlock)** — `super + shift + l`
- **Reload Quickshell** — `super + ctrl + r`
- **Omatunes** — `super + shift + p`
- **Mnemora (заметки)** — `super + shift + m`
- **Закрыть окно** — `super + q`
- **Toggle float** — `super + v`
- **Fullscreen** — `super + f`
- **Pseudo tile** — `super + p`
- **togglesplit (dwindle)** — `super + shift + j`
- **Exit Hyprland** — `super + shift + r`
- **Фокус окна (vim-style)** — `super + h / j / k / l`
- **Переключить workspace** — `super + 1..5`, а для `6..0` при втором мониторе
- **Переместить окно на workspace** — `super + shift + 1..5`, для `6..0` при втором мониторе
- **Special workspace `magic`** — `super + s` / `super + shift + s`
- **Скролл по workspaces** — `super + wheel`
- **Drag / resize окна** — `super + lmb / rmb`
- **Скриншот → буфер** — `print`
- **Скриншот → файл** — `shift + print`

Полный список — в `~/.config/hypr/velora/hypr/keybindings.lua`.

[⬆ Back to the Top](#Table-of-Contents)

<a name="Packages"></a>
<h3 align="center">📦 Установленные пакеты</h3>

<details>
<summary><b>📦 Pacman — основные</b></summary>

**Hyprland и инфраструктура:**
`hyprland` · `hyprlock` · `hyprshot` · `hypridle` · `polkit` · `hyprpolkitagent` · `xdg-desktop-portal-hyprland` · `xdg-desktop-portal-gtk` · `xorg-xwayland` · `qt5-wayland` · `qt6-wayland` · `qt5ct` · `qt6ct` · `lua` · `awww` · `quickshell` · `hyprsunset`

**Шрифты:** `noto-fonts` · `noto-fonts-cjk` · `noto-fonts-emoji` · `ttf-jetbrains-mono` · `ttf-nerd-fonts-symbols` · `ttf-nerd-fonts-symbols-common` · `ttf-liberation` · `ttf-dejavu` · `adwaita-fonts` · `gsfonts` · `xorg-fonts-misc`

**Аудио:** `pipewire` · `pipewire-pulse` · `pipewire-jack` · `wireplumber` · `pavucontrol` · `playerctl` · `opus` · `alsa-lib`

**Оболочка и утилиты:** `fish` · `starship` · `lsd` · `less` · `fastfetch` · `btop` · `wl-clipboard` · `curl` · `jq` · `desktop-file-utils` · `xdg-utils` · `gtk-update-icon-cache` · `xdg-terminal-exec`

**Приложения:** `firefox` · `telegram-desktop` · `obsidian` · `papers` · `file-roller` · `impression` · `qbittorrent` · `qt6-multimedia` · `gvfs` · `xdg-user-dirs`

**Темизация:** `papirus-icon-theme` · `adw-gtk-theme`

**Сеть и сервисы:** `nm-connection-editor` · `networkmanager-openvpn` · `udiskie` · `sound-theme-freedesktop` · `libnotify`

**Железо (по модулям):** `upower`, `power-profiles-daemon` (батарея); `brightnessctl` (подсветка); `ddcutil`, `i2c-tools` (всегда); `bluez`, `bluez-utils`, `blueman` (Bluetooth)

</details>

<details>
<summary><b>🌐 AUR — через <code>yay-bin</code></b></summary>

- `vesktop-bin` — Discord-клиент на Electron с патчами
- `ttf-material-symbols-variable-git` — Material Symbols (variable FILL/weight)
- `xcursor-pro-hyprcursor` — курсорная тема для hyprcursor
- `papirus-folders-git` — цветные папки для Papirus-Dark

</details>

<details>
<summary><b>📦 Пакеты Velora из GitHub releases</b></summary>

- `folio-velora` — файловый менеджер Folio
- `omatunes-velora` — музыкальный плеер Omatunes
- `omaview-velora` — просмотрщик изображений и видео Omaview
- `mnemora` — заметки Markdown Mnemora
- `papers` — просмотр PDF

</details>

[⬆ Back to the Top](#Table-of-Contents)

---

<!-- ===================== ADDITIONAL ===================== -->
<a name="Additional"></a>
<h2 align="center">🧩 Дополнительно</h2>

<a name="Mount-Disk"></a>
### 💽 Монтирование дополнительного диска

Подключение отдельного SSD (например, под игры) с автомонтированием через
`/etc/fstab`, строго по UUID. Инструкция включает выбор между `ext4` и `btrfs`
и проверку конфигурации до перезагрузки.

Полная инструкция — [`docs/Mount_disk.md`](docs/Mount_disk.md).

[⬆ Back to the Top](#Table-of-Contents)

<a name="Gaming"></a>
### 🎮 Установка и запуск игр

Игровая инфраструктура в три этапа: Steam + Proton, Lutris + Heroic (Epic / GOG),
MangoHud. Учитывает все конфигурации железа (NVIDIA / AMD / Intel).

Полная инструкция — [`docs/Gaming_setup.md`](docs/Gaming_setup.md).

[⬆ Back to the Top](#Table-of-Contents)
