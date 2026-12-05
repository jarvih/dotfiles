# Foot config

[foot](https://codeberg.org/dnkl/foot) is the terminal emulator on this desktop:
a Wayland-native, no-server-required VTE alternative. The whole configuration is one `foot.ini` — three settings on top of
foot's built-in defaults.

| File           | Contents                                              |
| -------------- | ----------------------------------------------------- |
| `foot.ini`     | The live config                                       |

## Settings

```ini
[main]
font=monospace:size=12

resize-by-cells=no
resize-delay-ms=0
```

- **`font=monospace:size=12`** — no family is pinned; fontconfig resolves
  `monospace` to whatever the system has set. Everything else in these dotfiles
  asks for JetBrainsMono Nerd Font by name, foot deliberately does not.
- **`resize-by-cells=no`** — by default foot rounds a window to a whole number
  of character cells, so a dragged edge snaps in font-sized steps. Off, the
  window takes exactly the size the compositor gives it and the leftover pixels
  become padding. This matters under niri, where columns are resized to
  proportions of the screen rather than to terminal-friendly numbers.
- **`resize-delay-ms=0`** — foot normally waits 100 ms of idle before reflowing
  the grid, to avoid re-wrapping on every frame of an interactive drag. At `0`
  the content follows the drag live, at the cost of doing the work on every
  frame.

Nothing else is set, so colors, padding, scrollback, key bindings and the rest
come from foot's compiled-in defaults. In particular the **Tokyo Dark palette
used by sway, waybar, rofi and nvim is not applied here** — the terminal keeps
foot's own default scheme.

## Usage

foot reads `$XDG_CONFIG_HOME/foot/foot.ini` (i.e. `~/.config/foot/foot.ini`),
and `~/.config/foot` is symlinked to this folder:

```sh
ln -s ~/.local/dotfiles/foot ~/.config/foot
```

Only `foot.ini` is read; this README sits next to it without effect. A
different file can be forced with `foot -c <path>`, and `foot --print-pid` /
`footclient` are available if the server mode is ever wanted — nothing here
uses them.
