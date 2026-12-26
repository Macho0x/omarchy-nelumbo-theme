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
- **Animated intros** — each still has a matching 5-second 4K one-shot intro in
  `backgrounds/intros/`, played by Omarchy once when the background loads and
  settling onto the still. Nothing keeps moving after the intro.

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
| `backgrounds/intros/` | Four 5-second 4K one-shot intros matched to the wallpapers |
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

### Animated intros

Omarchy plays a still's one-shot intro when the background loads: a matching
clip in the sibling `intros/` directory, so `1-sacred-bloom.webp` plays
`intros/1-sacred-bloom.mp4` once, then hands back to the WebP still.

| Wallpaper | Intro |
|---|---|
| Sacred Bloom | Pink and cyan light seed blooms into a soft iris reveal, with drifting bokeh, orbit glints and pond ripples, then settles on the still |
| Neon Water Garden | A pink-cyan ripple opens over the pond while lilies, motes and glints drift, then settles on the still |
| Midnight Bud | A lavender seed opens into the glowing bud and crescent, with twinkling stars and orbit glints, then settles on the still |
| Lotus Mandala | A warm gold seed unfolds into the mandala, with pulsing rings and counter-rotating glints, then settles on the still |

All four intros are 3840×2160, 30 fps, 5 seconds, H.264 High/yuv420p, with no
audio. Each intro runs once and ends on the exact still, so the wallpaper stops
moving when the clip finishes. Enable Omarchy's background intros with
`omarchy theme bg intro enable` and check with `omarchy theme bg intro status`;
the intro also needs Hyprland animations on. The two bonus wallpapers in
`extras/wallpapers/` remain stills.

## License

Theme configuration (palette, shell colors, README) is MIT — see
[LICENSE](LICENSE). Wallpapers are CC0 1.0; see [CREDITS.md](CREDITS.md).
