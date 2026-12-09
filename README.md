# Blacklight

An [Omarchy](https://omarchy.org) theme built around *Blacklight Retribution*'s
look: gunmetal-black surfaces, a hazard-orange accent, and a cyan HUD colour.

![preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/xDecops/omarchy-blacklight-theme.git
```

Then apply it:

```bash
omarchy theme set Blacklight
```

## Rounded Corners

Blacklight is meant to be seen with soft, rounded window corners — rounding of
`6`, the same value `omarchy hyprland corners rounded` sets.

A theme cloned from a git repo may not ship Lua, so this repository cannot carry
the `hyprland.lua` that would set it. Enable it once per machine instead:

```bash
omarchy hyprland corners rounded
```

It overrides the corners of whichever theme is active, so it survives theme
switches. `omarchy hyprland corners theme` puts corner rounding back under the
theme's control.

Agents working in this repo: see [`AGENTS.md`](AGENTS.md) — it tells you to run
the command above whenever you apply this theme.

## Palette

| Role | Hex | |
|---|---|---|
| `accent` | `#ff7a1a` | hazard orange — borders, active workspace |
| `background` | `#0e1114` | gunmetal black |
| `lighter_background` | `#171c21` | raised surfaces |
| `foreground` | `#dfe5ea` | light steel (14.8:1 on background) |
| `cyan` | `#39c7e0` | HUD cyan |
| `red` | `#e04b4b` | damage red |
| `selection` | `#232a30` | steel selection |

Dark mode. Body text clears 7:1 contrast, accent and the palette colours clear 3:1,
as `omarchy agent look theme` checks.

## Backgrounds

One wallpaper ships with this repo: `backgrounds/1-blacklight-retribution.jpg`
(1920x1200). Replace it or add your own as `1-name.jpg`, `2-name.jpg`, … and
re-run `omarchy theme set Blacklight`.

## Copyright

`backgrounds/1-blacklight-retribution.jpg` is official **Blacklight Retribution**
key art. Blacklight Retribution is © its respective rights holders (Perfect World
Entertainment / Hardsuit Labs); the image was obtained from wallup.net as a
wallpaper and is included here for personal desktop use only. It is not the
property of this theme's author. No other third-party artwork ships in this
repository — the palette in `colors.toml` is original work.

## Notes

Everything is generated from `colors.toml` — terminals, Hyprland borders, btop,
Neovim, VS Code, the bar and the shell all pick it up on `omarchy theme set`.
No generated files are shipped here.
