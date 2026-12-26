# Nelumbo

**Bubblegum pinks inside. Matrix green frame outside.**

An Omarchy dark theme built from Pink Pixel's *Pink Pixel Bubblegum* palette
for apps, while the desktop stays Matrix phosphor green.

- **Apps go Bubblegum** — terminals, Neovim, btop, Helix, Chromium, Obsidian,
  Qt apps and the rest generate from `colors.toml`: near-black `#060507`,
  lavender text `#e0a4fe`, hot pink `#ff4f9a`, mint `#8cf7c9`, cyan `#68ffff`.
- **Cursor / VS Code** use the real **Pink Pixel Bubblegum** extension via
  `vscode.json`.
- **Desktop stays Matrix** — Hyprland's active/inactive borders and the
  boot/login splash take explicit green pins from `colors.toml`, and
  `shell.toml` pins the bar, menus, notifications, OSD and lock screen to the
  Matrix green palette (`#0D0208` / `#00FF41`).
- **Live wallpapers** — each still has a matching 8-second 4K loop in
  `backgrounds/loops/`, so the pond, stars and mandala move under Omarchy's
  OWE background layer while the WebP stays the poster/fallback.

![Nelumbo preview](preview.png)

*Illustrative preview: Matrix-green bar and borders around Pink Pixel Bubblegum
windows, over the Sacred Bloom wallpaper.*

## Installation

```bash
omarchy theme install https://github.com/Macho0x/omarchy-nelumbo-theme.git
```

Or from Walker (`Super + Alt + Space`): **Install → Style → Theme**, then paste:

```text
https://github.com/Macho0x/omarchy-nelumbo-theme.git
```

### Keeping Cursor / VS Code in Pink Pixel Bubblegum

Omarchy drops `vscode.json` from themes cloned by `omarchy theme install`, so
the first install leaves `workbench.colorTheme` as the generated `Omarchy`
theme. To keep the exact Pink Pixel Bubblegum extension/theme, remove the
clone's git metadata and reapply:

```bash
cd ~/.config/omarchy/themes/nelumbo
rm -rf .git
omarchy theme set nelumbo
```

Omarchy installs `pinkpixel.pinkpixel-sweet-themes` in Cursor automatically if
it is missing, and sets `workbench.colorTheme` to `Pink Pixel Bubblegum`.

If you prefer the app-generated pink shell instead of the Matrix-green pin,
delete `shell.toml` from the theme directory and run `omarchy theme set
nelumbo` again.

## Included

| Path | What it does |
|---|---|
| `colors.toml` | Bubblegum app palette plus Matrix-green Hyprland and splash pins |
| `shell.toml` | Pins the Omarchy shell bar, menus, notifications, OSD and lock to Matrix green |
| `backgrounds/` | Four 3840×2160 wallpapers: Sacred Bloom, Neon Water Garden, Midnight Bud, Lotus Mandala |
| `backgrounds/loops/` | Four 8-second 4K live loops matched to the wallpapers |
| `extras/wallpapers/` | Two bonus wallpapers: Electric Lotus, Neon Lilies |
| `vscode.json` | Names the Pink Pixel Bubblegum extension/theme for Cursor and VS Code |
| `preview.png` | Illustrative desktop preview |
| `CREDITS.md` | Wallpaper sources and licenses |

## Palette

| Role | Hex | |
|---|---|---|
| background | `#060507` | Bubblegum editor background |
| foreground | `#e0a4fe` | Bubblegum lavender |
| accent | `#ff6ba8` | Bubblegum focus pink |
| selection | `#3b1329` | opaque `#ff4f9a30` over background |
| muted | `#7c6570` | Bubblegum comment grey |
| red | `#ff7fae` | Bubblegum ansiRed |
| yellow | `#ffe96c` | Bubblegum ansiYellow |
| orange | `#ffc2d8` | Bubblegum soft pink |
| green | `#8cf7c9` | Bubblegum ansiGreen (mint) |
| cyan | `#68ffff` | Bubblegum ansiCyan |
| blue | `#57dffd` | Bubblegum ansiBlue |
| magenta | `#ff4f9a` | Bubblegum ansiMagenta |
| brown | `#b0848f` | muted rose-brown derived from the palette |

Desktop pins:

| Surface | Value |
|---|---|
| Hyprland active border | `rgba(00ff41ee) rgba(008f11ee) 45deg` |
| Hyprland inactive border | `rgba(003b00aa)` |
| splash background / foreground / accent / error | `#0d0208` / `#00ff41` / `#00ff41` / `#f6fff6` |
| shell surfaces | `shell.toml` from the Matrix shell palette |

## Wallpapers

All four wallpapers are 3840×2160, single-frame WebP, dark-theme safe, and
under Omarchy's 6144 px long-edge limit. The photo-derived works start from
CC0 1.0 photos in the WordPress Photo Directory and are released CC0; the
Lotus Mandala is an original vector work. Full sources and credits are in
[CREDITS.md](CREDITS.md).

The two bonus wallpapers in `extras/wallpapers/` can be copied into
`backgrounds/` if you want all six in rotation.

### Live loops

Omarchy's OWE background player pairs a still with a video of the same basename
in the sibling `loops/` directory, so `1-sacred-bloom.webp` plays
`loops/1-sacred-bloom.mp4`.

| Wallpaper | Motion |
|---|---|
| Sacred Bloom | Slow breathing zoom, drifting bokeh, pond ripples and gold/cyan/pink orbit glints |
| Neon Water Garden | Slow floating pan, drifting motes and ripple rings around the lilies |
| Midnight Bud | Twinkling stars, drifting bokeh, orbit glints and a pulsing bud/crescent glow |
| Lotus Mandala | Pulsing center, radial ripple rings and counter-rotating glint rings |

All four loops are 3840×2160, 24 fps, H.264/yuv420p, 8-second seamless loops
with no audio. With the OWE 0.2.20 build currently shipped in Omarchy, theme
loops play on AC power while Hyprland animations are on; unplugged, OWE returns
to the still. `owe pause` holds the current frame and `owe resume` continues.
The two bonus wallpapers in `extras/wallpapers/` remain stills.

## License

Theme configuration (palette, shell colors, README) is MIT — see
[LICENSE](LICENSE). Wallpapers are CC0 1.0; see [CREDITS.md](CREDITS.md).
