# dotfiles

A keyboard-first, reproducible Linux environment for **research, note-taking, and fast writing**
on Arch Linux (Wayland). Everything is version-controlled, annotated, and deployable to any
machine with [GNU Stow](https://www.gnu.org/software/stow/).

The setup is tuned so that common actions — launching apps, switching displays and audio sinks,
looking up a definition, taking a note, compiling a paper — are 2–4 keystrokes away and never
require the mouse.

## Layout

Uses the [`dot-` / stow convention](https://github.com/aspiers/stow): each top-level directory
maps to a stow package; `dot-` becomes `.` on deployment.

```
dot-bashrc                     shell aliases, Wayland env vars, starship + fastfetch
dot-taskrc                     Taskwarrior config
dot-config/
  niri/config.kdl              compositor: input, outputs, layout, ~120 keybinds
  kanshi/config                multi-monitor profiles (laptop / docked / dual)
  waybar/                      status bar (niri window module + custom script modules)
  fuzzel/fuzzel.ini            app launcher and universal dmenu
  kitty/, alacritty/           terminals
  nvim/init.lua                research/writing Neovim setup (see below)
  tmux/tmux.conf               C-Space prefix, vim-style nav, hidden status bar
  mpd/, rmpc/                  music (daemon + terminal client)
  sioyek/prefs_user.config     shared highlights DB for the PDF reader
  mako/, swaylock/, btop/, fastfetch/, starship.toml
  kdeglobals/, kwalletrc/      KDE app integration on Wayland
  xdg-desktop-portal/          portal config for niri
  mango/config.conf            alternate Wayland tiling WM config
  theme/kubsidian/             the custom color system (see below)
dot-local/bin/                 13 hand-written scripts (see below)
```

## Highlights

### 1. Keyboard-first desktop (niri + fuzzel + tmux)

- Scrollable-column layout with 30/50/70% preset widths, tabbed columns, workspace overview.
- Input tuning: `caps:super` remap, compose key, repeat rate/delay tuned for muscle memory.
- tmux: `C-Space` prefix, `Alt+hjkl` pane nav without prefix, status bar off — the workspace
  lives in the waybar instead.
- ~120 keybinds in `niri/config.kdl`, discovered via the built-in hotkey overlay.

### 2. Research and writing (Neovim)

Modified from [kickstart-modular.nvim](https://github.com/nvim-lua/kickstart-modular.nvim),
extended for an academic workflow — 38 pinned plugins:

- **Zotero in the editor** — fuzzy-search the bibliography and insert citations
  (`telescope-zotero` + sqlite).
- **LaTeX** — `vimtex` with `latexmk` compilation, `texlab` LSP, PDF preview sync.
- **R statistics** — inline code chunk execution from the editor (`Nvim-R`).
- **Prose mode** — spell-check (en_GB) on open for `text/md/tex`, autosave after 1s idle,
  live word count in the status line, zen/twilight focus modes, live Markdown rendering,
  `MarkdownToPDF` command via pandoc.
- Completion/lint/format via blink.cmp, Treesitter, conform, mason — same tooling quality as a
  code editor, applied to writing.

### 3. Persistent "sticky notes" workspace

`sticky.sh` restores (or reconnects to) a tmux session with:

```
┌─────────────┬────────────┐
│ open.md     │ reminders  │
├─────────────┼────────────┤
│ ideas.md    │ task (CLI) │
└─────────────┴────────────┘
```

Three note files + Taskwarrior, rebuilt idempotently in under a second.

### 4. Works across devices

- `kanshi` display profiles: laptop-only, docked (1440p + laptop off), dual.
- `batteryoptions.sh` — one script, two power-management backends: auto-detects `asusctl`
  (ASUS ROG) vs `tlp` (ThinkPad) and runs the right commands, so the same keybinding works on
  both machines.
- `extmon.sh` — external-monitor brightness via DDC/CI, scrollable from waybar.
- `lid-sleep-toggle.sh` — suspend-on-lid-close via `systemd-inhibit`, toggleable, with a
  waybar indicator.

### 5. A home-made design system: **Kubsidian**

A monochrome, Obsidian-inspired palette (`#09090C` → `#F2F2F0`) specified once in
`dot-config/theme/kubsidian/` (palette spec + Qt/QML color singleton + terminal ANSI table) and
applied consistently to kitty, fuzzel, mako, waybar, starship, niri's focus ring, and Neovim.

## The scripts (`dot-local/bin/`)

| Script | What it does |
|---|---|
| `osd-bar.sh` | On-screen volume/brightness bars as ASCII, rendered through mako. Uses the D-Bus synchronous-hint protocol so the bar self-replaces instead of stacking; event-driven via `pactl subscribe` with a sysfs polling fallback; supports wpctl and pactl sources. |
| `sticky.sh` | Persistent sticky-notes tmux workspace (above). |
| `dictionary.sh` | Offline dictionary popup: sdcv in a floating kitty window (`Mod+D`). |
| `displaymenu.sh` | Fuzzel menu → `niri msg` to switch between laptop / external / extended displays. |
| `audio-output.sh` | Fuzzel picker over live PipeWire sinks; switches default sink and moves playing streams with it. |
| `batteryoptions.sh` | Backend-aware power profiles + battery-charge-limit management (asusctl / tlp). |
| `powermenu.sh` | Power off / reboot / suspend / logout / lock menu. |
| `filelaunch.sh` | Fuzzy file search (`fd` over $HOME) → `xdg-open`. |
| `pdf-compressor.sh` | Ghostscript loop that lowers DPI step by step until a target file size is met. |
| `backup-home.sh` | rsync home backup to an external disk with a curated exclude list (browser/Zotero caches…), progress display, dry-run flag. |
| `extmon.sh` | Waybar module for DDC/CI monitor brightness. |
| `lid-sleep-toggle.sh` | Toggle lid-suspend inhibition + waybar state module. |
| `powerprofileicon.sh` | Waybar module showing the active power profile. |

## Screenshots to capture

`Print` / `Ctrl+Print` / `Alt+Print` in niri already save PNGs to
`~/Pictures/Screenshots/` — these are the shots that show the setup best. Store them in a
`screenshots/` folder and embed them as a gallery at the top of this README.

- [ ] **Desktop at rest** — a typical working session: kitty and browser in separate
      columns, waybar on top, wallpaper, focus ring visible. The hero/front-page image.
- [ ] **Workspace overview** — `Mod+O`: the zoomed-out grid of every workspace at once.
- [ ] **Sticky-notes workspace** — run `sticky.sh`: the 2×2 tmux grid with the three nvim
      note panes (open / reminders / ideas) and Taskwarrior. The note-taking workflow in
      one image.
- [ ] **Markdown writing mode** — a note in Neovim with the live rendered preview floating
      over it (render-markdown) and the word count visible in the status line.
- [ ] **Zotero picker** — `<leader>sz` (`Telescope zotero`) fuzzy-searching the
      bibliography. Research-workflow proof.
- [ ] **LaTeX loop** — a `.tex` buffer beside its compiled PDF in zathura
      (vimtex + latexmk), cursor-linked.
- [ ] **Dictionary popup** — `Mod+D`: the floating sdcv lookup window.
- [ ] **fuzzel menus** — the app launcher plus one `--dmenu` script window (audio output
      `Mod+Shift+O` or the display menu) so the consistent Kubsidian styling shows.
- [ ] **OSD bar** — an `osd-bar.sh` ASCII volume or brightness bar caught on screen via
      mako.
- [ ] **Hotkey overlay** — `Mod+Shift+/`: the whole keymap rendered by niri in one shot;
      shows keyboard-first discoverability.
- [ ] **Theme close-up** — terminal with fastfetch + the boxed starship prompt; optionally
      next to the swatch table from `dot-config/theme/kubsidian/terminal-ansi.md`.
- [ ] **One shot per machine** — the laptop-only setup and the docked 1440p setup
      (kanshi profiles). Direct evidence the same config runs across devices.

## Install

Requires: `git`, `stow`, and the packages for your components (niri, waybar, fuzzel, kitty,
tmux, nvim, task, mpd, rmpc, mako, kanshi, swaybg, swaylock, sioyek, sdcv, wpctl, ddcutil,
brightnessctl, starship, fastfetch, pandoc, latexmk, zathura, R).

```sh
git clone https://github.com/soni-kushal/dotfiles.git ~/dotfiles
cd ~/dotfiles

# stow everything one package at a time
stow -t ~ dot-bashrc dot-taskrc dot-config dot-local
```

Notes:

- Scripts assume `$HOME/.local/bin` is on `PATH` (the bashrc sets it).
- `niri/config.kdl` spawns osd-bar, waybar, swaybg, polkit-agent and fcitx5 at startup; adjust
  for your hardware (wallpaper path, output modes are commented per machine: ThinkPad + ASUS
  ROG G14).
- Power management is automatic — `batteryoptions.sh` detects the active backend.
- Neovim installs plugins on first launch via `lazy.nvim`; `lazy-lock.json` pins exact
  versions for reproducibility.

## Credit

- [kickstart-modular.nvim](https://github.com/nvim-lua/kickstart-modular.nvim) as the Neovim
  starting point, extended here.
- [niri](https://github.com/YaLTeR/niri) — compositor and its documentation.
- [mango wiki](https://github.com/DreamMaoMao/mango/wiki) for the alternate WM config.
- [tokyonight](https://github.com/folke/tokyonight.nvim) / [modus](https://github.com/miikanissi/modus-themes.nvim)
  / [kanagawa](https://github.com/rebelot/kanagawa.nvim) themes in Neovim, plus the custom
  Kubsidian system.

## License

Personal configuration — take anything useful. Private/secret files (`.ssh`, `.aws`,
credentials, env files) are excluded via `.gitignore`.
