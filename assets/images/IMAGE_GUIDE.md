# Dr. Hadeel Al Qudah Clinic (`clinic-master`) — Image Asset Guide

Place your real clinic photography downloaded from **[@dr.hadeelalqudah](https://www.instagram.com/dr.hadeelalqudah/)** into this `assets/images/` directory using the **exact filenames** listed below before deploying.

Until local photos are placed here, `index.html` automatically falls back to curated, high-resolution Unsplash dermatology & aesthetic clinic photography (and a bespoke `HQ` deep-plum & cream-pearl serif SVG monogram for the clinic logo) so the site renders 100% finished immediately.

## Required Filenames & Recommended Dimensions

| Filename | Where It Appears | Recommended Aspect / Resolution | Notes |
| --- | --- | --- | --- |
| `logo.png` | Sticky header & footer brand mark | Square `1:1` transparent PNG, min `400×400px` | Automatically falls back to the bespoke `HQ` (`#251D24` / `#8B5A7C`) serif monogram SVG badge if not yet placed. |
| `doctor-portrait.jpg` | Editorial Hero showcase card | Portrait `4:5` or `3:4`, min `1200×1500px` | High-resolution portrait of Dr. Hadeel Al Qudah or signature clinic hero photo from `@dr.hadeelalqudah`. |
| `clinic-interior.jpg` | About & Clinic Standards section | Landscape `4:3` or `16:10`, min `1400×1050px` | Clean, bright interior shot showcasing the Khalda / Dabouq clinic environment and laser/treatment suite. |

## Pre-Launch Contact Placeholders (Edit Once in `CLINIC_CONFIG`)

Before publishing live, replace the three placeholder strings in `CLINIC_CONFIG` inside `index.html` (all buttons, WhatsApp builder links, phone links, and Google Maps buttons update automatically):

- `CLINIC_CONFIG.whatsapp`: replace `[INSERT_WHATSAPP_9627XXXXXXXX]` with the clinic's WhatsApp digits (e.g., `96279XXXXXXX`).
- `CLINIC_CONFIG.contact.phoneDisplay`: replace `[INSERT_PHONE_DISPLAY]` with the formatted phone number (e.g., `+962 7 9XXX XXXX`).
- `CLINIC_CONFIG.contact.googleMapsUrl`: replace `[INSERT_MAPS_URL]` with the verified Google Maps place link.

## Optimization & Deployment Checklist

1. **Compress before uploading:** Export `.jpg` files as progressive JPEG under **350 KB** for fast mobile 4G loading.
2. **Keep filenames exact:** Match lowercase filenames (`logo.png`, `doctor-portrait.jpg`, `clinic-interior.jpg`) for case-sensitive Netlify / Cloudflare Pages servers.
3. **Production SEO Note:** `<meta name="robots" content="noindex, nofollow" />` is active for staging previews. Switch to `index, follow` when launching on the production domain.
4. **Instant zero-build deployment:** Drag and drop the `dr-hadeel-al-qudah/` folder directly into **Netlify Drop** or connect it to **Cloudflare Pages** with no build command and output directory set to `/`.
