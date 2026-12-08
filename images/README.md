# Images: Pursuing the Next Frontier

## Logos (`images/logos/`): use exactly as supplied. Never redraw or recolor them.
| File | Used in | Notes |
|---|---|---|
| `toledo-wordmark.webp` | Nav bar, contact card, footer (all on white) | Primary Toledo rocket wordmark in navy + gold. It needs a light background because of the navy outline. |
| `for-toledo-shield.webp` | Hero (over the photo), footer (on a navy tile), favicon | Gold "For Toledo" shield with a transparent background. Ask for the original PNG/SVG for print-quality use. |
| `rcif.png` *(pending)* | RCIF section header | Not yet received. Replace the `pnf-logo-slot` div in `sidearm/pnf-content.html`; the instructions are in the HTML comment there. |

## Icons (`images/icons/`)
These are generated from the For Toledo shield, centered on a navy tile so the gold reads in light browser tabs.
`favicon.ico` (16/32/48), `favicon-32.png`, `icon-512.png`, `apple-touch-icon.png` (180), and `og-image.jpg` (1200x630 social share image).
`scripts/build.py` wires them into the GitHub Pages `<head>`. **On SIDEARM, the favicon is a site-wide setting**, not part of the feature page.

## Photos (`images/photos/`)
10 of the 13 photos from the Toledo 2026 Photo Pack are used, plus `football-glass-bowl-td.webp` (added later; its credit and source still need confirming in CREDITS.md). See `images/photos/CREDITS.md` for credits, sources, why 4 were left out, and the permission note.
Every photo shows its photographer credit on the page. Keep those captions.

### Still wanted (no verified 2026 photo yet, so no placeholder is shown)
The Excellence Fund section currently uses the Rockets Ascend mentoring photo. If Athletics can supply these, add them to that section:
- Academic advising / tutoring, or graduation
- Training table or sports nutrition staff
- Strength & conditioning, recovery, or sports science

Do not relabel an older or unrelated photo as one of these.

## Replacing a photo
Photos are normal `<img>` tags. Swap the `src`, update the `alt` text and the credit in the `figcaption`, then run `python3 scripts/build.py`.
Keep files under about 400 KB (the hero can be up to 600 KB). WebP at quality 75–80 is ideal.

**On SIDEARM**, image paths must be absolute URLs. Upload the `logos/` and `photos/` folders to the SIDEARM media library, then run:
```bash
python3 scripts/build.py --img-base https://<sidearm-image-host>/<folder>/
```
This writes `sidearm/pnf-content.sidearm.html` with every `images/...` path rewritten. Paste that file instead of `pnf-content.html`.
