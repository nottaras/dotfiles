# dotfiles

Personal macOS configuration managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Structure

- `amethyst/` — Amethyst window manager config
- `aws/` — AWS CLI config
- `brew/` — Homebrew packages, casks, and taps
- `bruno/` — Bruno API collections (`~/.bruno`). Secrets are in a `.env` file in each collection. Git ignores these files.
- `claude/` — Claude settings
- `config/` — `~/.config` (nvim, karabiner, linearmouse, starship)
- `git/` — gitconfig
- `idea/` — IntelliJ IDEA keymap
- `mac-library/` — macOS Library (Amethyst, Bruno, Ghostty, Vimari)
- `obsidian/` — Obsidian vault config
  - `shared/` — config for all vaults (settings, plugins, plugin settings, themes, snippets)
  - `vaults/<name>/` — config for one vault (enabled community plugins, bookmarks)
  - `link.sh` — links `shared/` and `vaults/<name>/` into each vault's `.obsidian` folder
- `sdkman/` — SDKMAN config
- `shell/` — zshrc, scripts (claude quick ask, work launcher)
- `vimium/` — Vimium exported options

## Manual installs (not available in Homebrew)

- [GoodLinks](https://goodlinks.app) — link manager
- [Perplexity](https://www.perplexity.ai) — AI search
- [Things 3](https://culturedcode.com/things/) — task manager
- [Toggl Track](https://toggl.com/track/) — time tracking
- [Vimari](https://github.com/televator-apps/vimari) — vim keybindings for Safari
  1. Download the latest `.dmg` from [releases](https://github.com/televator-apps/vimari/releases) and install
  2. In Safari → Settings → Extensions, enable Vimari
  3. Config is managed via `mac-library` stow package → `~/Library/userSettings.json`
- [Vimium](https://chromewebstore.google.com/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb) — vim keybindings for Chrome
  1. Install from Chrome Web Store
  2. To restore settings: open Vimium options → *Backup and Restore* → paste contents of `vimium/vimium-options.json`
  3. To save settings: export from Vimium options and overwrite `vimium/vimium-options.json`

## Why

Version-controlled dotfiles mean reproducible, portable setups across machines. New Mac? A few commands and you're back to a known-good state.

## How

**First-time setup on a new machine:**

```sh
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Clone this repo
git clone git@github.com:nottaras/dotfiles.git ~/.dotfiles

# Install all packages
brew bundle --file ~/.dotfiles/brew/brewfile

# Symlink configs
cd ~/.dotfiles
stow amethyst aws brew bruno claude config git mac-library sdkman shell

# Bruno secrets — not in git. Create these files with values from your password manager:
#   ~/.bruno/CRB/.env        AUTH_PASSWORD='...'
#   ~/.bruno/CRB Arix/.env   AUTH_PASSWORD_STG='...'  AUTH_PASSWORD_PRD='...'
# Run the "Auth" request first. It saves the token to the {{accessToken}} variable.

# Obsidian — close Obsidian first. Links each vault in obsidian/vaults/ at ~/Obsidian/<name>.
# Add a new vault:  ~/.dotfiles/obsidian/link.sh ~/Obsidian/<name>
# Run it again after Obsidian creates a new config file (for example hotkeys.json).
~/.dotfiles/obsidian/link.sh

# IntelliJ IDEA keymap — symlink into the JetBrains config for the installed version
# (replace 2026.1 with your current IntelliJ IDEA version)
mkdir -p ~/Library/Application\ Support/JetBrains/IntelliJIdea2026.1/keymaps
ln -sf ~/.dotfiles/idea/macOS\ personal.xml \
  ~/Library/Application\ Support/JetBrains/IntelliJIdea2026.1/keymaps/macOS\ personal.xml
# Then in IntelliJ IDEA: Settings → Keymap → select "macOS personal"
```

**Adding a new tool:**

```sh
brew install <tool>
brew bundle dump --force --file ~/.dotfiles/brew/brewfile
```
