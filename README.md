# Antigravity Themes

Curated collection of eye-comfortable cinematic & retro pixel-art UI themes for **Google Antigravity** — packaged as a single theme pack plugin with custom color palettes, Prism syntax highlighting, and lightweight animated SVG wallpapers (including native `rendering: "pixelated"` pixel art).

## Included Themes (6 Themes · 8 Presets)

| Theme | Mode | Aesthetic | Base | Accent |
| :--- | :---: | :--- | :---: | :---: |
| **Oblivion HUD** | Dark | Light Table & Bubbleship optical hairlines | `#0B0D0F` | Steel blue + surgical red |
| **Matrix CRT** | Dark | 1999 Digital Rain & Nebuchadnezzar CRT | `#050906` | Ice/mint-white + emerald-teal |
| **Minority Report** | Dark | PreCrime frosted glass wall & timeline scrubbers | `#091015` | Frosted ice-silver + Redball |
| **Retro Tetris** | Dark | 8-bit bevel Tetromino playfield & pixel HUD | `#0B0D14` | Classic 7-piece palette |
| **Game Boy DMG** | Light & Dark | 1989 dot-matrix LCD & RPG double-line frame | `#C4D4A0` / `#0E150F` | Olive green / backlit moss |
| **Poké Retro** | Dark & Light | Handheld Pokédex bezel & elemental RPG route | `#0D1019` / `#F3F0E6` | Crimson + Fire/Water/Grass/Electric |

All presets meet WCAG AA contrast floors (`>= 4.5:1` for body copy & primary controls, `>= 3.0:1` for accents & all 18 Prism syntax tokens) and honor `@media (prefers-reduced-motion: reduce)`.

---

### 1. Oblivion HUD (`Dark`)

Modeled after the minimalist Light Table and Bubbleship HUD graphics from *Oblivion* (2013): matte neutral charcoal base (`#0B0D0F`), razor-thin silver-white hairlines, muted steel-blue radar sweep, aviation altitude tapes, and sparse surgical-red markers — zero neon glow.

| Home | Chat |
| :---: | :---: |
| ![Oblivion HUD Home](previews/preview-oblivion-home.png) | ![Oblivion HUD Chat](previews/preview-oblivion-chat.png) |

---

### 2. Matrix CRT (`Dark`)

Modeled after the 1999 Blu-ray transfer of *The Matrix*: cool ice/mint-white leading heads (`#ECEDF1` / `#D8FFE8` / `#87DCBB`) with soft optical halation stepping through vivid emerald-teal (`#42DC9B` → `#12BA67`) into deep forest-teal over pure obsidian void, irregular mirrored half-width katakana rain, faint 4px CRT scanlines, numeric trace grids, and the `Call trans opt` / `Trace program: running` prompt.

| Home | Chat |
| :---: | :---: |
| ![Matrix CRT Home](previews/preview-matrix-home.png) | ![Matrix CRT Chat](previews/preview-matrix-chat.png) |

---

### 3. Minority Report (`Dark`)

Modeled after the PreCrime translucent glass wall from *Minority Report* (2002): bleach-bypassed noir steel-teal base (`#091015`), frosted milky-white concentric circular timeline scrubber rings, horizontal timestamp ruler tracks (`-01:30` to `+01:30`), gliding frosted playhead, and sparse muted Redball / Brownball status dots.

| Home | Chat |
| :---: | :---: |
| ![Minority Report Home](previews/preview-minority-home.png) | ![Minority Report Chat](previews/preview-minority-chat.png) |

---

### 4. Retro Tetris (`Dark`)

Crisp 8-bit arcade Tetris aesthetic rendered via Antigravity's native `rendering: "pixelated"` mode on a true `320×180` pixel grid: bevel-shaded Tetromino blocks stacked inside a brick-framed well, discrete `steps()` falling pieces, bitmap `SCORE`/`LEVEL`/`NEXT`/`LINES` HUD boxes, and a balanced 7-piece syntax palette.

| Home | Chat |
| :---: | :---: |
| ![Retro Tetris Home](previews/preview-tetris-home.png) | ![Retro Tetris Chat](previews/preview-tetris-chat.png) |

---

### 5. Game Boy DMG (`Light` + `Dark` Paired)

Nostalgic 1989 dot-matrix LCD + classic RPG dialog frame (100% original pixel art, zero copyrighted sprites). Ships as a paired preset — switch Antigravity between **Light** (classic pea-soup olive LCD) and **Dark** (night backlit moss LCD) to flip seamlessly between both.

#### Light Mode (Classic DMG LCD)
| Home | Chat |
| :---: | :---: |
| ![Game Boy DMG Light Home](previews/preview-gameboy-light-home.png) | ![Game Boy DMG Light Chat](previews/preview-gameboy-light-chat.png) |

#### Dark Mode (Night Backlit LCD)
| Home | Chat |
| :---: | :---: |
| ![Game Boy DMG Dark Home](previews/preview-gameboy-dark-home.png) | ![Game Boy DMG Dark Chat](previews/preview-gameboy-dark-chat.png) |

---

### 6. Poké Retro (`Dark` + `Light` Paired)

Classic handheld monster-catching RPG & Pokédex hardware homage (100% original geometric pixel art, zero copyrighted sprites or logos). Features a stepped crimson bezel with glass lens & 3 status LEDs, `LV`/`HP`/`DEX`/`EXP` bitmap status plates, geometric capture-capsule emblem, tall-grass route horizon, double-framed crimson RPG rails, an elemental Fire/Water/Grass/Electric/Psychic syntax palette, and **two compact animated pixel companions** (**Spark Mouse** & **Ember Lizard**) seated right above the chat composer — patrolling, flipping, hopping, and periodically firing a **2-frame electric lightning bolt** and **fire-breath stream** (with clean `prefers-reduced-motion` support).

#### Dark Mode (Night Route / Pokédex Dark)
| Home | Chat |
| :---: | :---: |
| ![Poké Retro Dark Home](previews/preview-poke-dark-home.png) | ![Poké Retro Dark Chat](previews/preview-poke-dark-chat.png) |

#### Light Mode (Day Route / Pokédex Cream)
| Home | Chat |
| :---: | :---: |
| ![Poké Retro Light Home](previews/preview-poke-light-home.png) | ![Poké Retro Light Chat](previews/preview-poke-light-chat.png) |

---

## Installation

### macOS / Linux

```bash
git clone https://github.com/hwanmago/antigravity-themes.git ~/.gemini/config/plugins/antigravity-themes
```

### Windows (PowerShell)

```powershell
git clone https://github.com/hwanmago/antigravity-themes.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-themes"
```

### Update

```bash
git -C ~/.gemini/config/plugins/antigravity-themes pull
```

---

## How to Apply

1. Open **Settings → Appearance → Preset** in Google Antigravity.
2. Select **Light** or **Dark** mode (`Game Boy DMG` and `Poké Retro` include both!).
3. Pick **Oblivion HUD**, **Matrix CRT**, **Minority Report**, **Retro Tetris**, **Game Boy DMG**, or **Poké Retro**.
4. Switch back to **Default** anytime under the same menu.

*(If you just cloned the repo and don't see the presets immediately, refresh or restart the Antigravity desktop app once.)*

---

## Validation

Validate the pack against the official Antigravity plugin loader rules:

```bash
agy plugin validate --strict https://github.com/hwanmago/antigravity-themes
```

---

## Disclaimer & License

- **Unofficial fan-made theme pack.** All themes, pixel art, and SVG assets are 100% original creations inspired by classic sci-fi film UI and retro hardware aesthetics. No copyrighted film stills, game sprites, trademarks, or proprietary fonts are included.
- Released under the [MIT License](LICENSE).
