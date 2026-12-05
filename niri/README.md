# Niri config

Personal [niri](https://github.com/YaLTeR/niri) configuration on Fedora Sway
Atomic, ported from the sway config in `../sway/`. Niri is a scrollable-tiling
Wayland compositor: windows live in a horizontally scrolling strip of columns
instead of a bsp tree.

## Layout of the files

`config.kdl` is the entry point and only holds input, gestures and output
settings; everything else is `include`d. Paths are relative to `config.kdl`, and
niri watches included files too, so live-reload works while editing any of them.

| File               | Contents                                                  |
| ------------------ | --------------------------------------------------------- |
| `config.kdl`       | Entry point, `include`s, keyboard/touchpad/mouse, outputs |
| `binds.kdl`        | All key, mouse and touchpad bindings                       |
| `layout.kdl`       | Gaps, column widths, focus ring, border, shadow, struts, animations |
| `workspaces.kdl`   | Named workspaces that always exist                         |
| `window-rules.kdl` | Per-application window rules                               |
| `startup.kdl`      | Processes spawned at session start                         |
| `misc.kdl`         | Hotkey overlay, screenshot path                            |

## Input

- xkb settings are left empty on purpose, so niri picks them up from
  `org.freedesktop.locale1` (`localectl set-x11-keymap`)
- Numlock on at startup
- Touchpad: tap-to-click and natural scroll
- Hot corners disabled (the overview is on `Mod+O` instead)

`Mod` is Super on a TTY session and Alt when niri runs nested in a window.

## Keybindings

Beyond the niri defaults, the notable ones:

| Key | Action |
|-----|--------|
| `Mod+Enter` | Terminal inside toolbox container (`alacritty -e toolbox enter`) |
| `Mod+Shift+Enter` | Plain `alacritty` terminal |
| `Mod+D` | Rofi app launcher (drun) |
| `Ctrl+Alt+Delete` | Rofi power menu (`~/.config/rofi/powermenu/powermenu.sh`) |
| `Mod+Q` | Close window |
| `Mod+H/J/K/L`, arrows | Focus column left / window down / window up / column right |
| `Mod+Shift+` same keys | Move column left/right, window down/up |
| `Mod+Ctrl+` same keys | Focus monitor in that direction |
| `Mod+Shift+Ctrl+` same keys | Move column to that monitor |
| `Mod+Home` / `Mod+End` | Focus first / last column (`+Shift` moves the column) |
| `Mod+U` / `Mod+I`, PgDn/PgUp | Focus workspace down / up |
| `Mod+Ctrl+` same keys | Move column to workspace down / up |
| `Mod+Shift+` same keys | Move the workspace itself down / up |
| `Mod+1`…`Mod+9` | Focus workspace by index |
| `Mod+Ctrl+1`…`9` | Move column to workspace by index |
| `Mod+Tab` | Switch to the previous workspace |
| `Mod+N` | Rename focused workspace via a rofi prompt |
| `Mod+Shift+N` | Clear the runtime workspace name |
| `Mod+O` | Toggle the overview |
| `Mod+R` / `Mod+Shift+R` | Cycle preset column widths forwards / backwards |
| `Mod+Ctrl+Shift+R` / `Mod+Ctrl+R` | Cycle preset window heights / reset window height |
| `Mod+Minus` / `Mod+Plus` | Column width −10% / +10% (`+Shift` for window height) |
| `Mod+F` / `Mod+Shift+F` / `Mod+M` | Maximize column / fullscreen / maximize to screen edges |
| `Mod+Ctrl+F` | Expand column to the available width |
| `Mod+C` / `Mod+Ctrl+C` | Center the column / center all visible columns |
| `Mod+V` / `Mod+Shift+V` | Move window to floating / switch focus floating↔tiling |
| `Mod+W` | Toggle tabbed column display |
| `Mod+Comma` / `Mod+Period` | Consume window into column / expel it out (also `Insert` / `Delete`) |
| `Print`, `Ctrl+Print`, `Alt+Print` | Screenshot area / screen / window |
| `Mod+Ctrl+E` | Mirror the focused output fullscreen with `wl-mirror` |
| `Mod+Shift+P` | Power off the monitors |
| `Mod+Escape` | Toggle the keyboard-shortcuts inhibitor (escape hatch) |
| `Mod+Shift+Escape` | Show the hotkey overlay |
| `Mod+Alt+Backspace` | Quit niri (asks for confirmation) |

Media, volume and brightness keys are bound to `wpctl`, `playerctl` and
`brightnessctl`, and keep working while the session is locked. Volume moves in
5% steps capped at 100%, brightness in 10% steps.

There is no lock-screen bind; locking is left to swayidle (see Autostart).

## Workspaces

`workspaces.kdl` declares `web`, `term` and `misc`. Declared workspaces always
exist in that order even when empty — the closest niri equivalent of sway's
persistent workspaces — and the waybar `niri/workspaces` module shows the name
instead of the index for them. So `Mod+1` is `web`, `Mod+2` is `term`,
`Mod+3` is `misc`. Niri keeps one empty unnamed workspace after the last one,
which is normal.

`Mod+N` renames the focused workspace at runtime; those names are not persisted
and the declared ones come back on restart.

## Appearance

- **Gaps**: 6px, no struts
- **Default column width**: 50% of the output; presets are 60%, 50%, 40%
- **Focus ring**: 2px, `#7fc8ff` active / `#505050` inactive; the border is off
- **Corners**: 3px radius on all windows, clipped to geometry
- **Animations**: enabled, `slowdown 0.8`
- Screenshots go to `~/Pictures/Screenshots/`

## Window rules

- WezTerm gets an empty `default-column-width` to work around its initial
  configure bug
- Firefox picture-in-picture opens floating (matches host and Flatpak app-ids)
- Microsoft Edge opens maximized — column-maximized, so waybar stays visible.
  The app-id is anchored so the Edge PWAs (`msedge-<id>-Default`) are not
  caught; matching on the title does not work because Edge puts a zero-width
  space in it
- Outlook and Teams PWAs (`msedge-<id>-Default`) open as 40% wide columns
- The Teams call popup, which carries the plain Edge app-id, is exempted from
  the Edge rule and floats 32px from the bottom-right corner instead
- Windows with an empty app-id and title open floating
- Password managers — Bitwarden (desktop, PWA and Edge extension popup) and
  KeePassXC — open floating at 1200×900
- GNOME Calculator, blueman and pavucontrol open floating at 800×600

## Autostart

- `swaybg` — wallpaper from `~/.cache/wallpaper.jpg`, `fill` mode (niri has no
  built-in background)
- `swayidle` — lock after 5 min, blank after 6 min, suspend after 16 min; also
  blanks after 1 min when already locked. Uses `niri msg action
  power-off-monitors`, since there is no `swaymsg` here

Waybar is not spawned here; it runs from the `waybar.service` user unit, see
[`../waybar/README.md`](../waybar/README.md).

Running niri as a session also supports xdg-desktop-autostart, which is easier
for anything shipping a `.desktop` file.
