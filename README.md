# PhoneBox Theme — Dark, monochrome, Apple-like

Portable PhoneBox **look** (no machine paths, no secrets):

- `phonebox-theme.json` — sanitized config excerpt:
  - `display` + `appearance`: theme `graphite`, glass, baby-neutral accent, no borders, no shadows, spacing
  - `pages`: layout of the 5 pages (home / launcher / monitor / musik / fokus)
  - `shortcuts`: id, label, icon, colour, icon style only — **no `cmd`/`args`**, fill them on each PC
- `wallpaper.png` — near-black gradient that suppresses the native glass rainbow mesh

## Apply on another PC

1. Install PhoneBox on the new PC (its agent writes a fresh `config.json`).
2. Back up that PC's `config.json`.
3. Open `phonebox-theme.json`, copy its contents into the PC's
   `AppData\Roaming/PhoneBox/config.json` while keeping that PC's machine-specific
   keys (`shortcuts[].cmd`, `lan`, `phones`, tokens whatever).
   Or copy the `display`/`appearance` blocks through Settings > Display/Appearance instead.
4. Copy `wallpaper.png` to the same folder and re-upload it in Settings (or keep the local one).
5. Restart PhoneBox.

This file purposely omits: absolute paths, commands, USB/phone serials, LAN certs, API tokens.