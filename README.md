# aerospace-config

My personal configuration for [AeroSpace](https://github.com/nikitabobko/AeroSpace),
a tiling window manager for macOS.

## Contents

- [`.aerospace.toml`](./.aerospace.toml) — the AeroSpace configuration (keybindings, gaps, workspaces, layout defaults, and a `service` binding mode).

## Usage

AeroSpace reads its config from `~/.aerospace.toml` (or `~/.config/aerospace/aerospace.toml`).
Symlink it from this repo so changes stay version-controlled:

```sh
ln -sf "$PWD/.aerospace.toml" ~/.aerospace.toml
```

Then reload AeroSpace:

```sh
aerospace reload-config
```

## Highlights

- Vim-style focus and window movement (`alt-h/j/k/l`).
- Workspaces bound to number and letter keys (`alt-1..9`, `alt-a..z`).
- A `service` mode (`alt-shift-;`) for layout resets, joins, and config reload.
