# My Neovim Config

Lua config built on [lazy.nvim](https://github.com/folke/lazy.nvim). Plugin versions are pinned in `lazy-lock.json`.

- Leader key: `<Space>`
- Colorscheme: catppuccin (kanagawa and rose-pine are also loaded)
- Neovide settings (font, zoom, clipboard) live in `lua/options.lua`

## Layout

```
init.lua              entry point (options -> keymaps -> lazy)
lua/options.lua       editor options, Neovide settings
lua/keymaps.lua       keymaps and helper autocmds
lua/config/lazy.lua   lazy.nvim bootstrap + the list of ACTIVE plugin files
lua/plugins/*.lua     one file per plugin spec
```

Only the files listed in `lua/config/lazy.lua` are loaded. Other files in `lua/plugins/` (nvim-cmp, telescope, neo-tree, nvim-tree, codeium, ...) are unused alternatives or backups.

## Requirements

Install these before the first launch. A missing item is the usual cause of first-run errors.

| Tool | Why it's needed |
|------|-----------------|
| **Neovim >= 0.12** (author uses 0.13) | The config uses current LSP and treesitter APIs. Older versions fail. |
| **git** | lazy.nvim bootstrap and all plugin installs |
| **C compiler** (gcc, clang or MSVC/zig) + **make** | Compiles treesitter parsers |
| **tree-sitter-cli** | Required by nvim-treesitter (`main` branch) to build parsers |
| **Rust toolchain** (`cargo`, `rustc`) | `blink.cmp` runs `cargo build --release` on install (`fuzzy.implementation = "prefer_rust"`) |
| **Node.js + npm** | Mason installs several LSPs and tools with npm (tailwindcss, html, css, emmet, prettier, eslint_d) |
| **Python 3 + pip + venv** | Mason installs python tools (black, isort, ruff, ty, debugpy) in venvs |
| **Go** | Mason installs `delve` (Go debugger) with `go install` |
| **ripgrep** (`rg`) | fzf-lua live grep |
| **fd** | fzf-lua file finder, venv-selector |
| **fzf** | fzf-lua backend |
| **lazygit** | `<leader>lg` |
| **yazi** | `<leader>-` file manager |
| **curl, unzip, tar, gzip, wget** | Mason downloads and unpacks packages |
| **Nerd Font** | Icons (lualine, bufferline, snacks, noice). Set it as the terminal font. |
| System clipboard tool | `xclip`/`xsel`/`wl-clipboard` on Linux; built in on macOS and Windows |

Optional: `neovide` (GUI), a Nerd Font such as `ComicShannsMono Nerd Font` (the Neovide font in `options.lua`), and `pylyzer`.

Mason installs these itself on first start, which needs the runtimes above:

- LSP: `lua_ls`, `rust_analyzer`, `ty`, `tailwindcss`, `html`, `cssls`, `emmet_ls`
- Tools: `prettier`, `stylua`, `isort`, `black`, `eslint_d`, `ruff`, `ty`
- Debug adapters: `delve`, `debugpy`

## Install: Linux

### Arch / CachyOS / Manjaro

```sh
sudo pacman -S --needed neovim git base-devel tree-sitter-cli rust nodejs npm \
  python python-pip go ripgrep fd fzf lazygit yazi curl unzip tar gzip wget \
  xclip wl-clipboard ttf-jetbrains-mono-nerd
```

### Debian / Ubuntu

The `apt` Neovim is usually too old. Install 0.12 or newer from the [releases](https://github.com/neovim/neovim/releases), a PPA or a snap.

```sh
sudo apt update
sudo apt install -y git build-essential curl unzip tar gzip wget \
  nodejs npm python3 python3-pip python3-venv golang ripgrep fd-find fzf xclip wl-clipboard
sudo ln -sf "$(which fdfind)" /usr/local/bin/fd      # Debian names it fdfind

# Neovim (latest stable, prebuilt)
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
sudo ln -sf /opt/nvim-linux-x86_64/bin/nvim /usr/local/bin/nvim

# Rust, then tree-sitter-cli
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"
cargo install --locked tree-sitter-cli
# or: sudo npm install -g tree-sitter-cli

# lazygit and yazi
go install github.com/jesseduffield/lazygit@latest   # add ~/go/bin to PATH
cargo install --locked yazi-fm yazi-cli
```

### Fedora

```sh
sudo dnf install -y neovim git gcc gcc-c++ make tree-sitter-cli rust cargo nodejs npm \
  python3 python3-pip golang ripgrep fd-find fzf lazygit curl unzip tar gzip wget xclip wl-clipboard
cargo install --locked yazi-fm yazi-cli
```

Install a Nerd Font from https://www.nerdfonts.com/font-downloads. Unzip it into `~/.local/share/fonts`, run `fc-cache -fv`, then select it in your terminal.

## Install: macOS

```sh
brew install neovim git tree-sitter-cli rust node python go ripgrep fd fzf lazygit yazi \
  curl wget unzip
xcode-select --install                    # C compiler and make
brew install --cask font-jetbrains-mono-nerd-font
```
**macOS users:** this branch is not for macOS. Use the [`mac_version`](https://github.com/ishanshre/my-neovim-config/tree/mac_version) branch instead.

Set the Nerd Font in your terminal (iTerm2, Ghostty, kitty, ...).

## Install: Windows

Native Windows works. WSL2 with the Linux steps above is easier and more reliable. If you stay native, run these in PowerShell:

```powershell
winget install Neovim.Neovim Git.Git OpenJS.NodeJS Python.Python.3.12 GoLang.Go `
  Rustlang.Rustup BurntSushi.ripgrep.MSVC sharkdp.fd junegunn.fzf JesseDuffield.lazygit `
  sxyazi.yazi 7zip.7zip GnuWin32.UnZip
winget install zig.zig                    # C compiler used by treesitter (or install VS Build Tools)
winget install ezwinports.make            # make
cargo install --locked tree-sitter-cli
winget install DEVCOM.JetBrainsMonoNerdFont
```

Then:

1. Install the Visual Studio Build Tools ("Desktop development with C++") if you want the MSVC Rust toolchain. `rustup` asks for it.
2. Restart the terminal so `PATH` updates.
3. Select the Nerd Font in Windows Terminal.
4. yazi needs `file` from Git for Windows on `PATH`. Set `YAZI_FILE_ONE` to `C:\Program Files\Git\usr\bin\file.exe`.

Config location on Windows: `$env:LOCALAPPDATA\nvim`.

## Install the config

Back up any existing config first.

**Linux / macOS**

```sh
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null
mv ~/.local/share/nvim ~/.local/share/nvim.bak 2>/dev/null
mv ~/.local/state/nvim ~/.local/state/nvim.bak 2>/dev/null
mv ~/.cache/nvim ~/.cache/nvim.bak 2>/dev/null

git clone git@github.com:ishanshre/my-neovim-config.git ~/.config/nvim
nvim
```

**Windows (PowerShell)**

```powershell
git clone git@github.com:ishanshre/my-neovim-config.git $env:LOCALAPPDATA\nvim
nvim
```

## First launch

1. lazy.nvim bootstraps itself and installs all plugins. Wait for it to finish and press `q`.
2. `blink.cmp` compiles with cargo. This takes a minute. If it fails, check `cargo --version`.
3. Mason installs the LSPs and tools. Watch progress with `:Mason`.
4. Treesitter parsers compile in the background. This needs a C compiler and `tree-sitter-cli`.
5. Restart Neovim, then run:

```vim
:Lazy restore     " match the exact plugin versions in lazy-lock.json
:checkhealth      " look for ERROR lines; fix what's missing
```

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `tree-sitter` not found / parser build errors | Install `tree-sitter-cli` and a C compiler, then run `:TSUpdate` |
| `blink.cmp` build or fuzzy library error | Install Rust, then `:Lazy build blink.cmp`. As a fallback, set `fuzzy.implementation = "lua"` in `lua/plugins/blink_cmp.lua`. |
| Mason package fails to install | Check that `npm`, `python3 -m venv`, `go` and `unzip` work, then `:MasonUpdate` and retry |
| Boxes or `?` instead of icons | Install a Nerd Font and select it in the terminal |
| Copy/paste doesn't use the system clipboard | Install `xclip` or `wl-clipboard` (Linux) |
| `fd` / `rg` not found in fzf-lua | Install them (on Debian, link `fdfind` to `fd`) |
| Yazi or lazygit don't open | Install them and make sure they are on `PATH` |
| Old Neovim errors (`vim.lsp.config`, treesitter) | Upgrade to Neovim 0.12 or newer |

## Plugins (active)

**Core / UI:** lazy.nvim, snacks.nvim, which-key, noice.nvim, nvim-notify, nui.nvim, lualine, incline, catppuccin, kanagawa, rose-pine, smear-cursor, nvim-cursorline, mini.nvim, render-markdown

**LSP / completion:** nvim-lspconfig, mason.nvim, mason-lspconfig, mason-tool-installer, fidget, blink.cmp, friendly-snippets, conform.nvim

**Editing:** nvim-treesitter, nvim-autopairs, nvim-ts-autotag, ts-comments, vim-visual-multi, vim-sleuth, nvim-colorizer

**Navigation / files:** fzf-lua, yazi.nvim, toggleterm

**Git:** gitsigns, lazygit.nvim, vim-fugitive, vim-rhubarb

**Debug / Python:** nvim-dap, nvim-dap-ui, nvim-dap-go, nvim-dap-python, mason-nvim-dap, venv-selector

## Key mappings (selection)

| Key | Action |
|-----|--------|
| `<leader>ff` / `fg` / `fb` | Find files / live grep / buffers (fzf-lua) |
| `gd` / `gr` / `gI` | LSP definition / references / implementation |
| `<leader>rn` / `ca` | LSP rename / code action |
| `<leader>lg` | LazyGit |
| `<leader>-` / `cw` | Yazi at current file / cwd |
| `<leader>vs` | Select Python venv |
| `.` / `,` / `<leader>q` | Next / previous / close buffer |
| `<leader>sv` / `sh` / `sc` | Vertical split / horizontal split / close split |
| `jk` (insert) | Escape |
| `<leader>pa` / `pr` / `pn` | Copy absolute path / relative path / file name |
