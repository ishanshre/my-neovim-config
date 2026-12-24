# My Neovim Config

Lua config built on [lazy.nvim](https://github.com/folke/lazy.nvim). Plugin versions are pinned in `lazy-lock.json`.

> **macOS users: use the `mac_version` branch, not `main`.** This branch is the macOS-compatible version of the config.

- Leader key: `<Space>`
- Colorscheme: catppuccin (kanagawa and rose-pine are also loaded)
- Neovide settings (font, zoom, Cmd+C/V clipboard) live in `lua/options.lua`

## Layout

```
init.lua              entry point (options -> keymaps -> lazy)
lua/options.lua       editor options, Neovide settings
lua/keymaps.lua       keymaps and helper autocmds
lua/config/lazy.lua   lazy.nvim bootstrap + the list of ACTIVE plugin files
lua/plugins/*.lua     one file per plugin spec
```

Every file in `lua/plugins/` is listed in `lua/config/lazy.lua`; comment an import out to disable a plugin.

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
| System clipboard | Built in on macOS (`pbcopy`/`pbpaste`) |

Optional: `neovide` (GUI), a Nerd Font such as `ComicShannsMono Nerd Font` (the Neovide font in `options.lua`), and `pylyzer`.

Mason installs these itself on first start, which needs the runtimes above:

- LSP: `lua_ls`, `rust_analyzer`, `ty`, `tailwindcss`, `html`, `cssls`, `emmet_ls`
- Tools: `prettier`, `stylua`, `isort`, `black`, `eslint_d`, `ruff`, `ty`
- Debug adapters: `delve`, `debugpy`

## Install: macOS

```sh
brew install neovim git tree-sitter-cli rust node python go ripgrep fd fzf lazygit yazi \
  curl wget unzip
xcode-select --install                    # C compiler and make
brew install --cask font-jetbrains-mono-nerd-font
```

Set the Nerd Font in your terminal (iTerm2, Ghostty, kitty, ...).

## Install the config

Back up any existing config first.

```sh
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null
mv ~/.local/share/nvim ~/.local/share/nvim.bak 2>/dev/null
mv ~/.local/state/nvim ~/.local/state/nvim.bak 2>/dev/null
mv ~/.cache/nvim ~/.cache/nvim.bak 2>/dev/null

git clone -b mac_version git@github.com:ishanshre/my-neovim-config.git ~/.config/nvim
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
| Copy/paste doesn't use the system clipboard | Not expected on macOS; check `:checkhealth provider` |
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
