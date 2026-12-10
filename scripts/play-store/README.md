# Google Play Store Asset Generator

Reproducible pipeline for generating Google Play Store **Phone screenshots** (`1080×1920`), the **Feature Graphic** (`1024×500`), and the **3:1 GitHub README banner** (`1800×600`) for **TRMNL Buddy** (`ink.trmnl.android.buddy`).

All typography, colors, and textures follow the official `trmnl.com` design system. See [DESIGN_SPEC.md](DESIGN_SPEC.md) for the full visual specification and brand tokens.

---

## Quick Start

```bash
python3 scripts/play-store/generate_listing_assets.py \
  --config scripts/play-store/config.v2.4.0.json
```

Outputs are written to the `output_dir` configured in the JSON file (for example `project-resources/google-play/generated/v2.4.0/`), including an all-in-one `preview-grid.png` contact sheet.

### Prerequisites
- **Python 3.9+**
- **Pillow:** `pip3 install pillow`
- **Google Chrome or Chromium** installed locally (used in headless mode to render HTML/CSS + `TRMNL Sans` variable font — no Node/npm packages required)
  - On macOS, `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` is auto-detected.
  - To use a custom browser path, set `CHROME_BIN=/path/to/chrome`.

---

## Workflow for a New Release (e.g., `v2.21.0`)

### Step 1 — Capture Raw App Screenshots

Save raw device screenshots under `project-resources/screenshots/v<X.Y.Z>-<device>/`.

#### Capture Tips
- **Use Light Mode** on the app UI (contrasts cleanly with the matte charcoal bezels and warm `trmnl.com` grounds).
- **Keep Privacy Mode enabled** so device IDs and MAC addresses are obfuscated (`9•••5Z`, `28:••:••:••:••:98`).
- **Avoid debug-only sections** (such as "Development Tools" in Settings) when capturing store screenshots.
- **Don't worry about the status bar or camera punch-hole** — the script crops them out automatically.

#### Recommended Screen Slots

| Config Slot | What to Capture | Used In |
|---|---|---|
| `phone_dashboard` | TRMNL Devices dashboard with battery/WiFi bars & live preview | Phone Hero (Slides 1–2), Feature Graphic |
| `phone_preview` | Full-screen Device Preview showing crisp e-ink display content | Phone Hero (Slide 2 layer) |
| `phone_battery_chart` | Device Details screen with voltage, RSSI & Battery History chart | Phone Slide 3, Feature Graphic |
| `phone_blog_posts` | Content Hub (Blog Posts or Announcements with rich cards) | Phone Slide 4 |
| `phone_recipes_catalog` | Recipes Catalog showing popular plugins & bookmarks to install | Phone Slide 5 |
| `phone_settings` | Settings showing Security/Biometric Lock, Battery History & Alerts | Phone Slide 6 |

---

### Step 2 — Create a New Release Config

Copy the latest config and update the version, output path, and screenshot file paths:

```bash
cp scripts/play-store/config.v2.4.0.json scripts/play-store/config.v2.21.0.json
```

In `scripts/play-store/config.v2.21.0.json`, update:
1. `"version"`: e.g. `"v2.21.0"`
2. `"output_dir"`: e.g. `"project-resources/google-play/generated/v2.21.0"`
3. `"screenshots"`: point each slot to your new raw PNGs (paths are relative to the repository root).

---

### Step 3 — Generate & Visually Inspect

```bash
python3 scripts/play-store/generate_listing_assets.py \
  --config scripts/play-store/config.v2.21.0.json
```

Open `project-resources/google-play/generated/v2.21.0/preview-grid.png` to verify:
- The panoramic seam between Phone Slide 1 and Slide 2 flows smoothly.
- No Android status bar icons, camera punch-holes, or gesture bars are visible inside the phone frames.
- Headlines fit cleanly without awkward wrapping and all phone bezels align on the same horizontal baseline.

---

### Step 4 — Tune Cropping (If Using a Different Device Resolution)

Default crop fractions in `config.v2.4.0.json` are calibrated for Pixel 6 Pro (`1440×3120`):

```json
"crop": {
  "phone": { "top": 0.047, "bottom": 0.020 }
}
```

If you capture on a different phone and see a sliver of the status bar or gesture pill (or if the top app bar is clipped), adjust `top` / `bottom` as a fraction of the raw image height:
- Formula: `fraction = pixels_to_remove / raw_image_height`

---

### Step 5 — Customizing Copy or Themes

Edit any slide's `eyebrow`, `headline`, `subtitle`, or `theme` directly in the JSON config without touching Python code.

Available official `trmnl.com` theme names:
- `"dark"` (`#27231F` charcoal — Hero & Feature Graphic)
- `"paper"` (`#F2EFE9` warm e-paper)
- `"sage"` (`#B8B7A2`)
- `"sand"` (`#D9C3A0`)
- `"clay"` (`#CCA28F`)
- `"lavender"` (`#CDC6DD`)
- `"rose"` (`#D4B5A8`)

---

### Step 6 — Upload to Google Play Console

In **Google Play Console → Grow users → Store presence → Main store listing**:

1. **Feature graphic (`1024×500`):** Upload `feature-graphic.png`.
2. **Phone screenshots (`1080×1920`):** Upload `phone/01_hero_left.png` through `phone/06_privacy_settings.png` **in exact numerical order** so `01_hero_left.png` and `02_hero_right.png` sit adjacent as a seamless panoramic hero.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `Google Chrome or Chromium not found` | Install Google Chrome or run with `CHROME_BIN=/path/to/chrome python3 ...` |
| `ModuleNotFoundError: No module named 'PIL'` | Install Pillow: `pip3 install pillow` |
| `Missing screenshot for slot '...'` | Check the relative path in `config.*.json` (paths are resolved from the repo root) |
| Status bar or camera dot still visible | Increase `crop.phone.top` by `0.005`–`0.010` and re-run |
| Headline wraps to 3+ lines and shifts layout | Keep phone headlines to **4–6 words** (2 lines max) |
