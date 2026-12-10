# Google Play Store Listing — Design Specification & Asset Pipeline

This document specifies the visual identity, layout architecture, copy guidelines, and reproducible asset generation pipeline for **TRMNL Buddy** (`ink.trmnl.android.buddy`) on Google Play.

---

## 1. Visual Direction & Brand Alignment

The Play Store visual system directly mirrors the official **[trmnl.com](https://trmnl.com/)** design language (`lander_v2`) and matches sister app **TRMNL Display** (`ink.trmnl.android`), adapted for a portrait phone companion experience:

- **Tactile e-Paper Aesthetic:** Warm paper surfaces, subtle SVG paper grain, crisp dark ink, and calm visual hierarchy — immediately distinguishable from generic backlit SaaS apps.
- **High Contrast Against Google Play's White Canvas:** Every slide sits on a rich, deliberate ground color (warm dark espresso/charcoal, warm paper, sage, sand, clay) so cards pop cleanly in Play Store's horizontal carousel.
- **Payoff First, Depth Second:** Lead with the device dashboard and live e-ink display preview in a seamless 2-slide panoramic hero, then walk through battery health charts, TRMNL news & blog hub, device catalog, and privacy/customization controls.
- **Clean Device Framing:** Raw Android camera punch-holes, status bar icons, and gesture navigation bars are cropped out automatically before compositing into minimal matte-charcoal phone bezels.

---

## 2. Official Design Tokens (from `trmnl.com`)

### 2.1 Color Palette

| Token | Hex | Role |
|---|---|---|
| `--orange` | `#F8654B` | TRMNL signature brand accent (eyebrow dots, glow accents) |
| `--orange-dark` | `#E05B44` | Pressed / deep accent |
| `--dark-band-a` | `#27231F` | Hero panoramic slide & Feature Graphic ground (warm charcoal) |
| `--dark-band-b` | `#322D28` | Secondary dark surface / device bezel |
| `--dark-floor` | `#1B1917` | Deep shadow / hardware frame |
| `--dark-ink` | `#EFEBE4` | Primary text on dark grounds |
| `--dark-ink-2` | `rgba(239, 235, 228, 0.76)` | Secondary text on dark grounds |
| `--paper` | `#F2EFE9` | Warm e-paper light ground — Battery Health slide |
| `--well` | `#F6F4F0` | Elevated paper surface |
| `--ink` | `#22201E` | Primary display ink on light/section grounds |
| `--ink-2` | `rgba(34, 32, 30, 0.74)` | Secondary subtitle ink on light/section grounds |
| `--sec-sage` | `#B8B7A2` | Official TRMNL section ground — Content Hub slide |
| `--sec-sand` | `#D9C3A0` | Official TRMNL section ground — Device Catalog slide |
| `--sec-clay` | `#CCA28F` | Official TRMNL section ground — Privacy & Settings slide |
| `--sec-lavender` | `#CDC6DD` | Optional TRMNL section ground (available for future slides, e.g. Diagnostics / Widget) |
| `--sec-rose` | `#D4B5A8` | Optional TRMNL section ground (available for future slides, e.g. Creator Analytics) |

### 2.2 Typography

- **Typeface:** `TRMNL Sans` (OFL 1.1 open-source variable font, bundled locally in `scripts/play-store/fonts/trmnl-sans-latin-wdth-wght.woff2`).
- **Weights & Scale (Phone `1080×1920`):**
  - **Eyebrow / Kicker:** `21px`, weight `580`, uppercase, letter-spacing `0.12em`
  - **Headline (Standard Slide):** `72px`, weight `440`, line-height `1.06`, letter-spacing `-0.028em`
  - **Headline (Panoramic Hero Left):** `88px`, weight `430`, line-height `1.04`, letter-spacing `-0.03em`
  - **Headline (Panoramic Hero Right):** `74px`, weight `420`, line-height `1.06`, letter-spacing `-0.025em`
  - **Subtitle:** `31–33px`, weight `360–380`, line-height `1.36–1.38`

### 2.3 Surface Texture
All grounds include a subtle 4%–5.5% opacity SVG fractal-noise paper grain overlay matching `trmnl.com`'s `--grain` token.

---

## 3. Asset Inventory & Google Play Dimensions

| Asset Type | Dimensions (px) | Format | Output Path |
|---|---|---|---|
| **Phone Screenshots** (6 slides, incl. 2-slide panoramic hero) | `1080 × 1920` (9:16) | 24-bit PNG (no alpha) | `project-resources/google-play/generated/<version>/phone/` |
| **Feature Graphic** | `1024 × 500` | 24-bit PNG (no alpha) | `project-resources/google-play/generated/<version>/feature-graphic.png` |
| **Preview Contact Sheet** | Auto | PNG | `project-resources/google-play/generated/<version>/preview-grid.png` |

---

## 4. Slide Narrative & Storyboard

### 4.1 Phone Gallery (`1080 × 1920` × 6 slides)

| Slide | File | Ground | Eyebrow | Headline | Raw Screenshot Slot |
|---|---|---|---|---|---|
| **1–2** *(Panoramic)* | `01_hero_left.png` + `02_hero_right.png` | Dark `#27231F` | `TRMNL BUDDY` / `LIVE PREVIEW` | *"Your TRMNL displays, right in your pocket."* / *"Check every screen at a glance."* | `phone_dashboard` + `phone_preview` (angled portrait phones spanning the center seam) |
| **3** | `03_battery_health.png` | Paper `#F2EFE9` | `BATTERY HEALTH` | *"Track battery life over time."* | `phone_battery_chart` |
| **4** | `04_content_hub.png` | Sage `#B8B7A2` | `CONTENT HUB` | *"Stay updated with TRMNL news."* | `phone_blog_posts` |
| **5** | `05_device_catalog.png` | Sand `#D9C3A0` | `DEVICE CATALOG` | *"Explore supported e-ink hardware."* | `phone_device_catalog` |
| **6** | `06_privacy_settings.png` | Clay `#CCA28F` | `PRIVACY & CONTROL` | *"Built for privacy & customization."* | `phone_settings` |

### 4.2 Feature Graphic (`1024 × 500`)
- Dark `#27231F` ground with subtle paper grain and warm radial `#F8654B` accent glow.
- Left: TRMNL Buddy app icon + `COMPANION APP FOR TRMNL` eyebrow + **"TRMNL Buddy"** wordmark + subtitle + feature pills.
- Right: Two overlapping angled portrait phones (`phone_dashboard` in front, `phone_battery_chart` peeking behind).

---

## 5. Raw Screenshot Capture & Cropping Rules

### 5.1 What to Capture for a New Release
When capturing fresh screenshots for a new version (e.g., `v2.21.0`), save them under `project-resources/screenshots/v<X.Y.Z>-<device>/`:

**Phone (Portrait, Light Mode recommended):**
1. `phone_dashboard` — TRMNL Devices dashboard with privacy obfuscation enabled, showing battery/WiFi bars and live e-ink display preview
2. `phone_preview` — Full-screen Device Preview showing crisp e-ink screen content
3. `phone_battery_chart` — Device Details screen showing voltage, RSSI, and Battery History chart
4. `phone_blog_posts` — Content Hub (Blog Posts or Announcements tab with rich cards)
5. `phone_device_catalog` — Device Catalog showing brand logos & filter chips (or Device Diagnostics / Glance Widget on newer releases)
6. `phone_settings` — Settings screen showing Privacy / Biometric Lock, Battery History, and Low Battery Alerts (avoid scrolling to debug-only Development Tools)

### 5.2 Automatic System-Chrome Cropping
To eliminate camera punch-holes, status bar clocks/icons, and Android gesture pills, the generator crops raw screenshots automatically before framing:
- **Phone crop defaults** (`crop.phone` calibrated for Pixel 6 Pro `1440×3120`): `top: 0.047` (~147px), `bottom: 0.020` (~62px).
- All crop fractions are configurable per release in `config.v*.json`.

---

## 6. How to Regenerate Assets for a New Release

### Prerequisites
- macOS / Linux with **Python 3.9+** + **Pillow** (`pip3 install pillow`)
- **Google Chrome** or **Chromium** installed locally (used headlessly for crisp HTML/CSS/variable-font rendering)

### Steps
1. Copy `scripts/play-store/config.v2.4.0.json` to `scripts/play-store/config.v<X.Y.Z>.json`.
2. Update `"version"`, `"output_dir"`, and the paths under `"screenshots"` to point to your new raw screenshots.
3. Run the generator from the repository root:
   ```bash
   python3 scripts/play-store/generate_listing_assets.py --config scripts/play-store/config.v<X.Y.Z>.json
   ```
4. Inspect `project-resources/google-play/generated/v<X.Y.Z>/preview-grid.png` to verify all slides at a glance.
5. Upload the PNGs from `phone/` (in exact numerical order) and `feature-graphic.png` to Google Play Console.
