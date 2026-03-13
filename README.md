# Build a Better Shell: Zsh + Oh My Zsh + Powerlevel10k from Scratch

Your default terminal doesn't have to look like it's stuck in 1985. This guide walks through every step needed to replace your stock shell experience with something that looks sharp, surfaces useful information at a glance, and actually helps you type faster.

By the end you'll have five things working together: the **Zsh** shell, the **Oh My Zsh** plugin framework, the **Powerlevel10k** prompt theme, **autosuggestions** drawn from your command history, and real-time **syntax highlighting** that color-codes your input before you hit Enter.

---

## Overview of the Stack

**Zsh** replaces Bash as your interactive shell. It's backward-compatible with most Bash scripts but brings substantially richer tab completion, globbing, and spelling correction out of the box.

**Oh My Zsh** sits on top of Zsh and gives you a managed way to install themes and plugins through a single config file (`~/.zshrc`) instead of manually sourcing scripts.

**Powerlevel10k** is a prompt theme purpose-built for speed. It renders asynchronously (so your shell never feels sluggish), ships with a guided setup wizard, and can display git status, language versions, cloud contexts, and more — all in a compact, customizable prompt line.

**zsh-autosuggestions** watches your history and ghosts a predicted completion after your cursor as you type. Accept it with the right-arrow key and you'll rarely type the same long command twice.

**zsh-syntax-highlighting** paints your command green when it resolves to a valid program and red when it doesn't, giving you instant visual feedback before execution.

---

## Prerequisites

You'll need `git` and either `curl` or `wget` installed. On macOS, make sure [Homebrew](https://brew.sh) is available. Windows users should work inside WSL rather than PowerShell.

---

## 1 · Get Zsh on Your Machine

Pick the command that matches your package manager:

```bash
# Debian, Ubuntu, Mint, Pop!_OS, etc.
sudo apt install zsh

# Arch, Manjaro, EndeavourOS
pacman -S zsh

# Fedora
sudo dnf install zsh

# macOS (Homebrew)
brew install zsh
```

Confirm the binary is present and reasonably up to date:

```bash
zsh --version
```

Anything at 5.0.8 or above is fine.

### Make Zsh your login shell

```bash
chsh -s $(which zsh)
```

Then **log out completely and log back in** — just opening a new tab isn't enough on most systems. After logging in, verify:

```bash
echo $SHELL
```

You should see a path ending in `zsh`.

> **If `chsh` fails:** Your system may require the shell path to appear in `/etc/shells`. Open that file, confirm `/usr/bin/zsh` (or wherever `which zsh` points) is listed, and retry. On corporate-managed machines you may need to ask IT, or set Zsh as the startup command inside your terminal emulator's profile settings instead.

---

## 2 · Layer On Oh My Zsh

Oh My Zsh gives you a structured `~/.zshrc`, a library of built-in plugins, and a standard location for third-party add-ons. Install it with one line:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

If you don't have `curl`, use `wget` instead:

```bash
sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

The installer backs up any existing `~/.zshrc`, drops in a fresh one, and immediately launches a Zsh session managed by the framework. You're ready to start adding a theme and plugins.

---

## 3 · Install a Nerd Font (Required for Full Icon Support)

Powerlevel10k can fall back to plain ASCII, but its best prompt styles use special glyphs — branch icons, lock symbols, folder indicators — that only render correctly with a patched font. The recommended choice is **MesloLGS NF**, a Meslo variant specifically prepared for Powerlevel10k.

Grab all four weights:

- [Regular](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Regular.ttf)
- [Bold](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold.ttf)
- [Italic](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Italic.ttf)
- [Bold Italic](https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold%20Italic.ttf)

On most operating systems, double-clicking a `.ttf` file opens a preview with an "Install" button. Do this for all four files.

### Point your terminal emulator at the new font

Installing the font system-wide isn't enough — your terminal app needs to be told to use it.

| Terminal | Where to change it |
|---|---|
| **GNOME Terminal** | Preferences → your profile → Text Appearance → enable Custom font → pick `MesloLGS NF Regular` |
| **macOS Terminal.app** | Preferences → Profiles → Text → Change (under Font) → choose the `MesloLGS NF` family |
| **iTerm2** | Preferences → Profiles → Text → Font dropdown → `MesloLGS NF` |
| **Windows Terminal** | Settings → Profiles → Defaults → Appearance → Font face → type `MesloLGS NF` |
| **VS Code** | Settings → search `terminal.integrated.fontFamily` → enter `MesloLGS NF` |
| **Alacritty** | In `alacritty.toml`, set `[font.normal]` family to `MesloLGS NF` |
| **Kitty** | In `kitty.conf`, set `font_family MesloLGS NF` |

A comprehensive list for other emulators lives in the [Powerlevel10k font documentation](https://github.com/romkatv/powerlevel10k/blob/master/font.md).

---

## 4 · Add Powerlevel10k Through Oh My Zsh

Clone the theme into Oh My Zsh's custom themes folder:

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
```

Open `~/.zshrc` in whatever editor you prefer and locate the `ZSH_THEME` line. Replace its value:

```bash
ZSH_THEME="powerlevel10k/powerlevel10k"
```

Reload the config:

```bash
source ~/.zshrc
```

### The Setup Wizard

The moment you reload, Powerlevel10k launches an interactive wizard. It first checks whether your font renders special characters (diamonds, locks, arrows) — answer honestly, because it tailors the available styles to what your terminal can actually display. Then you'll walk through a series of style choices: prompt layout, color palette, separator shapes, whether to show the clock, whether old prompts should shrink to a single line as you scroll, and more.

Every choice is saved to `~/.p10k.zsh`. Nothing is permanent — relaunch the wizard whenever you want a fresh look:

```bash
p10k configure
```

---

## 5 · Add Productivity Plugins

### Autosuggestions

Clone into Oh My Zsh's plugin directory:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions \
  "${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"
```

### Syntax Highlighting

```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  "${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"
```

### Activate both in `~/.zshrc`

Find the `plugins=(...)` block and update it. You can include any other Oh My Zsh plugins you like — `git` is enabled by default and provides dozens of handy aliases:

```bash
plugins=(
  git
  zsh-autosuggestions
  zsh-syntax-highlighting
)
```

> **Ordering matters:** `zsh-syntax-highlighting` should be the final entry in the list. Loading it last ensures it can see all other widgets and aliases that were registered before it.

Reload one more time:

```bash
source ~/.zshrc
```

You should immediately see ghost-text suggestions and color-coded commands as you type.

---

## 6 · Optional Tweaks Worth Knowing About

### Useful built-in Oh My Zsh plugins

These are already bundled — just add the name to your `plugins` array:

- `z` — fuzzy-jump to frequently visited directories (type `z proj` instead of `cd ~/work/projects`)
- `sudo` — press `Esc` twice to prepend `sudo` to your last command
- `copypath` — copies your working directory to the clipboard
- `copyfile` — copies a file's contents to the clipboard
- `web-search` — run `google "your query"` straight from the shell
- `docker` / `kubectl` / `npm` — tab-completion for popular CLI tools

### Terminal color schemes

A good color scheme pairs nicely with Powerlevel10k. Some popular choices: Dracula, Catppuccin, One Dark, Gruvbox, Tokyo Night, and Nord. Most ship as importable profiles for iTerm2, Windows Terminal, and GNOME Terminal.

### Performance tip: instant prompt

During `p10k configure`, you'll be asked about "instant prompt." Enabling it lets Powerlevel10k render a prompt immediately on shell startup — even before Oh My Zsh and your plugins finish loading. This virtually eliminates perceived startup lag. If you skipped it during setup, re-run the wizard and say yes.

---

## Quick-Reference: Important Paths

| Path | Role |
|---|---|
| `~/.zshrc` | Primary config file — edit this to change your theme, plugins, aliases, and environment |
| `~/.p10k.zsh` | Powerlevel10k's generated config — the wizard writes here, but you can hand-edit it too |
| `~/.oh-my-zsh/` | Framework root |
| `~/.oh-my-zsh/custom/themes/powerlevel10k/` | Where the Powerlevel10k repo lives |
| `~/.oh-my-zsh/custom/plugins/` | Home for third-party plugins you cloned |

---

## If Something Goes Wrong

**Garbled symbols or empty squares in the prompt** — the Nerd Font isn't active. Double-check that you installed all four MesloLGS NF files *and* updated your terminal's font setting. Restart the terminal completely after changing fonts.

**The wizard never appeared** — run `p10k configure` by hand. If that command isn't found, `~/.zshrc` probably isn't sourcing the theme. Verify the `ZSH_THEME` line and make sure the clone landed in the right directory.

**Shell still shows Bash after reboot** — run `echo $SHELL`. If it doesn't end in `zsh`, the `chsh` command either wasn't run or didn't stick. Check `/etc/shells` and retry.

**Noticeable lag when opening a new tab** — enable instant prompt (see the performance tip above). Also audit `~/.zshrc` for heavy initializers like `nvm`, `conda`, `pyenv`, or `rbenv` — each of these can add 100–300 ms. Most of them support lazy-loading patterns that defer initialization until you actually invoke the tool.

---

## Every Command in One Block

Copy-paste friendly. Adjust the first install command for your OS.

```bash
# 1 — Install Zsh (pick your distro)
sudo apt install zsh              # Debian / Ubuntu
# pacman -S zsh                   # Arch / Manjaro
# sudo dnf install zsh            # Fedora
# brew install zsh                # macOS

# 2 — Switch your login shell to Zsh
chsh -s $(which zsh)
# Log out and back in after this step

# 3 — Install the Oh My Zsh framework
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 4 — Clone the Powerlevel10k theme
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"

# 5 — Clone the autosuggestions plugin
git clone https://github.com/zsh-users/zsh-autosuggestions \
  "${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"

# 6 — Clone the syntax-highlighting plugin
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
  "${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"

# 7 — Update ~/.zshrc:
#     • Set ZSH_THEME="powerlevel10k/powerlevel10k"
#     • Set plugins=(git zsh-autosuggestions zsh-syntax-highlighting)

# 8 — Reload and run the wizard
source ~/.zshrc
```
