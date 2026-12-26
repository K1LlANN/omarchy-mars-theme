# Mars

A dark, dusty-red theme for [Omarchy](https://omarchy.org) — near-black
warm-brown surfaces, a dusty orange accent, and warm off-white text. Ships
with 6 wallpapers (1920x1080), from a dusty horizon to a close-up of the
red planet's surface.

![Preview](preview.png)

## Install

Omarchy can install a theme straight from a git repository:

```bash
omarchy theme install https://github.com/bjorksander-netizen/omarchy-mars-theme.git
```

The theme is cloned into `~/.config/omarchy/themes/mars` and applied
immediately. Later updates:

```bash
omarchy theme update
```

Or pick it from the switcher:

```bash
omarchy theme switcher
```

### Manual install

```bash
git clone https://github.com/bjorksander-netizen/omarchy-mars-theme.git \
  ~/.config/omarchy/themes/mars
omarchy theme set mars
```

### Bahasa Indonesia

```bash
omarchy theme install https://github.com/bjorksander-netizen/omarchy-mars-theme.git
```

Omarchy akan meng-clone tema ini ke `~/.config/omarchy/themes/mars` dan
langsung mengaktifkannya. Ganti wallpaper dengan `omarchy theme bg next`.

## Palette

| Role            | Color     |
| --------------- | --------- |
| background      | `#120d0b` |
| dark background | `#0c0807` |
| darker          | `#070504` |
| lighter surface | `#231814` |
| foreground      | `#eadbcd` |
| accent          | `#e08a5a` |
| selection       | `#3a2117` |
| muted           | `#9a7f6f` |

The accent is a dusty orange that stays readable on the near-black warm
surfaces. The secondary ANSI colors are muted and earthy — dusty reds, sand
yellows and sage greens — so terminal output remains distinguishable without
fighting the Mars palette.

## What's inside

| File          | Purpose                                                        |
| ------------- | -------------------------------------------------------------- |
| `colors.toml` | The whole theme. Omarchy generates terminal, btop, GTK, editor, shell and app colors from these values. |
| `backgrounds/` | 6 wallpapers, cycled with `omarchy theme bg next`.             |
| `preview.png` | 1920x1080 preview used by the theme switcher.                   |

## Backgrounds

| File                  | Size      |
| --------------------- | --------- |
| `1-dusty-horizon.png` | 1920x1080 |
| `2-crescent-mars.png` | 1920x1080 |
| `3-red-planet.png`    | 1920x1080 |
| `4-mars-rover.png`    | 1920x1080 |
| `5-mars-ridge.png`    | 1920x1080 |
| `6-mars-surface.png`  | 1920x1080 |

## License

The theme configuration (`colors.toml`, this README) is released under the
MIT License — see [LICENSE](LICENSE).

The wallpapers in `backgrounds/` are **not** covered by that license. Their
original source and copyright ownership are unknown; they are bundled here so
the theme looks complete. Check the rights before redistributing them further.
