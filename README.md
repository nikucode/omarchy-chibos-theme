<div align="center">

<br/>

# Chibos Theme

**A pastel-pink, liquid-glass take on Lifeless for Omarchy.**  
Warm charcoal base · Blush and rose accents · Translucent shell surfaces

<br/>

![Omarchy](https://img.shields.io/badge/Omarchy-Quattro-ffc5d3?style=for-the-badge&labelColor=1a1818)
![Mode](https://img.shields.io/badge/Mode-Dark-1a1818?style=for-the-badge&labelColor=ffc5d3)
![License](https://img.shields.io/badge/License-MIT-ffc5d3?style=for-the-badge&labelColor=1a1818)

<br/>

</div>

---

![Chibos Theme preview](./preview.webp)

---

## Install

```bash
omarchy theme install https://github.com/nikucode/omarchy-chibos-theme.git
```

Omarchy clones the theme into `~/.config/omarchy/themes/chibos`, applies it, and generates the terminal configs and app colors from `colors.toml`.

```bash
# Reapply after editing the theme
omarchy theme set chibos

# Update a git-installed theme
omarchy theme update

# Go back to the stock Lifeless theme
omarchy theme set lifeless
```

### Zen Browser

`userChrome.css` is included for Zen Browser users who want the pastel-pink chrome. Copy it into your Zen profile's `chrome/` folder, make sure `toolkit.legacyUserProfileCustomizations.stylesheets` is enabled in `about:config`, and restart Zen:

```bash
cp userChrome.css ~/.config/zen/<profile>/chrome/userChrome.css
```

---

## Palette

<div align="center">

|  | Role | Hex |
|:---:|:---|:---|
| ![#1a1818](https://placehold.co/20x20/1a1818/1a1818) | Background (warm charcoal) | `#1a1818` |
| ![#dcd6ce](https://placehold.co/20x20/dcd6ce/dcd6ce) | Foreground (pale sage-white) | `#dcd6ce` |
| ![#ffc5d3](https://placehold.co/20x20/ffc5d3/ffc5d3) | Accent (pastel pink) | `#ffc5d3` |
| ![#ff8fa3](https://placehold.co/20x20/ff8fa3/ff8fa3) | Red (rose pink) | `#ff8fa3` |
| ![#e07a98](https://placehold.co/20x20/e07a98/e07a98) | Yellow (deep rose) | `#e07a98` |
| ![#f78ca9](https://placehold.co/20x20/f78ca9/f78ca9) | Green (pastel pink) | `#f78ca9` |
| ![#ffb3c6](https://placehold.co/20x20/ffb3c6/ffb3c6) | Cyan (soft pink) | `#ffb3c6` |
| ![#ffd4de](https://placehold.co/20x20/ffd4de/ffd4de) | Blue (pale blush) | `#ffd4de` |
| ![#f2c6e0](https://placehold.co/20x20/f2c6e0/f2c6e0) | Magenta (pale rose-lilac) | `#f2c6e0` |
| ![#ffc5d3](https://placehold.co/20x20/ffc5d3/ffc5d3) → ![#482930](https://placehold.co/20x20/482930/482930) | Hyprland border gradient | `#ffc5d3 → #482930` |

</div>

---

## What's included

| File | What it themes |
|:---|:---|
| `colors.toml` | Master palette, terminal opacity/blur, Hyprland border gradient |
| `shell.toml` | Translucent Omarchy shell surfaces — bar, launcher, menus, popups, notifications, tooltips |
| `shell.lock.toml`, `hyprlock.conf` | Lock screen tokens and colors |
| `starship.toml` | Starship prompt palette |
| `btop.theme`, `cava/config` | btop and cava color palettes |
| `helix.toml`, `hermes.yaml`, `obsidian.css` | Helix, Hermes and Obsidian colors |
| `claude.json`, `pi.json`, `t3code.json`, `vscode-theme.json` | Claude, Pi, T3 Code and VS Code palettes |
| `hyprland-preview-share-picker.css` | Hyprland share-picker colors |
| `userChrome.css` | Zen Browser chrome colors |
| `chromium.theme` | Chromium title bar tint |
| `backgrounds/` | Included wallpapers |

---

## Material

- **Surfaces:** translucent charcoal panels over blur — bar at 56 %, popups at 58 %, notifications at 62 %, launcher at 58 %.
- **Rims:** thin pastel-pink borders with a subtle solid-to-gradient treatment.
- **Terminals:** 82 % opacity with blur, set in `colors.toml` and applied by Omarchy's generated terminal configs.
- **Contrast:** blush highlights stay readable over the warm charcoal base, while warm terracotta and amber remain as secondary accents.

> **Note:** Themes installed from a git repository cannot ship Lua files, terminal configs or `vscode.json` — Omarchy regenerates those from `colors.toml`. This repository only includes static color files and wallpapers that install cleanly.

---

## Backgrounds

Two wallpapers live in [`backgrounds/`](./backgrounds): `station.jpg` (a quiet platform under a heavy sky) and `courtyard.jpg` (a garden and engawa at dusk). Cycle them with `omarchy theme bg next` or pick one from the background switcher; swap in your own images whenever you like.

---

## Credits

- Original **Lifeless** theme by [@themiddlechildreal](https://github.com/themiddlechildreal/omarchy-lifeless-theme).
- **Chibos Theme** variant by [nikucode](https://github.com/nikucode).
- Inspired by [Glisse](https://glisse.kelvinzhang.com/) and Apple's Liquid Glass.

## License

[MIT](./LICENSE)
