# Editorial Floating Bar

A drop-in replacement for Omarchy's built-in `omarchy.bar` (`clonedFrom: "omarchy.bar"`) that splits horizontal glassy and opaque bars into **three slim floating pill islands** aligned to your window outer gaps — while preserving all built-in widgets, popouts, drag-and-drop reordering, and vertical fallbacks.

![Editorial Floating Bar preview](./preview.png)

## Features

- **Three floating pill islands** on horizontal `glassy` and `opaque` bars:
  - Left pill: menu + workspaces
  - Center pill: `centerBegin` + `center` + `centerEnd` grouped seamlessly (with a notch-beside-right fallback)
  - Right pill: tray + status icons + battery
- **Slim `31px` total footprint** (`5px` outer edge margin + `26px` pill height at default `size-horizontal: 26`, `9px` horizontal inner padding, `18px` screen-edge margins matching `gaps_out`).
- **Crisp selective blur**: keeps the full-width bar surface transparent between pills so Hyprland's `bar-glassy` blur (`ignore_alpha = 0.3`) blurs strictly inside the rounded pills (`0.78` alpha) and leaves wallpaper gaps sharp.
- **Full stock parity**: preserves every bar widget, popout anchor alignment, tooltip, drag-and-drop reordering, Quake console `consoleBlend`, edge mist, `underFullscreen` input pass-through, `omarchy bar` CLI commands, and clean fallback to the standard strip on vertical (`left`/`right`) and clear (`none`) bars.
- **Live themed**: zero hardcoded hex colors — binds solely to `Commons.Color.*`, `Style.*`, and `Util.mix(...)`.

## Warm Editorial Suite

Part of a matching suite of drop-in Omarchy shell plugins:

- [Command Palette](https://github.com/2bb6sfxysv-ops/omarchy-command-palette) — replaces `omarchy.menu`
- [Editorial Image Picker](https://github.com/2bb6sfxysv-ops/omarchy-editorial-image-picker) — replaces `omarchy.image-picker`
- **Editorial Floating Bar** (this repo) — replaces `omarchy.bar`
- [Editorial Dock](https://github.com/2bb6sfxysv-ops/omarchy-editorial-dock) — replaces `omarchy.dock`

## Installation

```bash
omarchy plugin add https://github.com/2bb6sfxysv-ops/omarchy-editorial-bar.git --enable
omarchy bar background glassy
omarchy restart shell
```

## Removal

```bash
omarchy bar reset
omarchy plugin remove io.github.2bb6sfxysv-ops.editorial-bar
omarchy restart shell
```

## External Dependencies & Security Notes

- Contains only `Bar.qml` and `BarModel.js` (Omarchy loads built-in bar widgets and indicators directly from the system plugin registry, so no extra widget or indicator copies are bundled).
- Calls only standard Omarchy CLI tools already used by `omarchy.bar` (`omarchy-bar`, `omarchy-hyprland-workspace-layout-toggle`, etc.).
- No `sudo` or `pkexec`, no network calls, and does not modify user configuration files.

## License & Credits

MIT License — see [LICENSE](./LICENSE). Based on Omarchy's built-in `omarchy.bar` plugin by David Heinemeier Hansson and the Omarchy contributors.
