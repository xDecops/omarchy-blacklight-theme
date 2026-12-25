# Agent instructions — Blacklight

An [Omarchy](https://omarchy.org) theme. If you are an agent asked to set up,
apply, or tweak it for the user, read this first.

## Rounded corners are part of the look

Blacklight is meant to run with soft window corners: `decoration:rounding = 6`,
`rounding_power = 3`.

This repo cannot carry that setting. Omarchy drops every `*.lua` from a theme
cloned from git (Lua runs code), so a `hyprland.lua` here is ignored on install.
The machine has to be told once, outside the theme:

```bash
omarchy hyprland corners rounded
```

Run it whenever you apply this theme, and whenever the user asks for the
theme's look, rounded corners, or "make it look like the preview". It overrides
the corners of whichever theme is active, so it survives later theme switches.

Verify it took:

```bash
omarchy hyprland corners   # must print: rounded
hyprctl -j getoption decoration:rounding   # must be 6
```

To hand corner rounding back to the theme: `omarchy hyprland corners theme`.

## Screensaver art

The theme does not carry the screensaver. Omarchy's screensaver reads
`~/.config/omarchy/branding/screensaver.txt` for every theme, so
`omarchy theme set` will not apply it — copy the shipped art when you set the
theme up:

```bash
cp branding/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
omarchy-launch-screensaver force
```

Do not regenerate the art casually. The screensaver's cell size is compiled in
and it never scales, so the 25×11 grid is what sets both the on-screen size
(~434×435 px) and the dot count — smaller means coarser, not sharper. If the
user asks for a different size or density, follow the recipe in `README.md`.

## Applying the theme

- `omarchy theme refresh` re-applies the current theme's configs — colours,
  borders, app tints — **without** touching the wallpaper. Use this to fix a
  half-applied theme.
- `omarchy theme set Blacklight` while Blacklight is already active **cycles to
  the next wallpaper**. Never run it just to re-apply; it changes the user's
  background out from under them.
- Confirm afterwards: `omarchy theme current` prints `Blacklight`, and
  `hyprctl configerrors` is empty.

## Repo notes

- Only `backgrounds/1-blacklight-retribution.jpg` is tracked in git. Any other
  wallpaper here is a local-only file the `.gitignore` deliberately excludes —
  do not commit it, and do not delete it without asking.
- Everything generated (terminals, Hyprland borders, btop, Neovim, VS Code, the
  shell) comes from `colors.toml`. Never commit generated files; a shipped file
  replaces the generated one for everyone.
