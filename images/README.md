# Images: Pursuing the Next Frontier

## Logos (`images/logos/`): use exactly as supplied, never redraw or recolor
| File | Used in | Notes |
|---|---|---|
| `for-toledo-shield.webp` | Hero | Gold "For Toledo" shield, transparent background. Ask for the original PNG/SVG for print-quality use. |
| `toledo-wordmark.webp` | Contact card (white background) | Primary Toledo rocket wordmark, navy + gold. Needs a light background because of the navy outline. |
| `rcif.png` *(pending)* | RCIF panel header | Not yet received. Replace the `pnf-logo-slot` div in `sidearm/pnf-content.html` (instructions are in the HTML comment there). |

## Photo shot list (`images/photos/`)
Pull these from the UT Athletics photo staff / utrockets.com galleries / the SIDEARM media library. Use recent, high-energy, Toledo-only imagery, and avoid opponents' logos.

| Filename | Slot | Size (min) | Subject / crop |
|---|---|---|---|
| `hero.jpg` | Hero background | 2400×1350 | Glass Bowl at night or the team run-out. Subject on the **right**; the left side gets a dark overlay for text. |
| `rcif-football.jpg` | RCIF row | 1200×900 (4:3) | Football: celebration or big play |
| `rcif-mbb.jpg` | RCIF row | 1200×900 | Men's Basketball in Savage Arena |
| `rcif-wbb.jpg` | RCIF row | 1200×900 | Women's Basketball in Savage Arena |
| `rcif-vb.jpg` | RCIF row | 1200×900 | Volleyball: kill or team huddle |
| `saef-academics.jpg` | SAEF row | 1200×900 | Student-athlete with an advisor/tutor, or at graduation |
| `saef-nutrition.jpg` | SAEF row | 1200×900 | Training table or sports-nutrition staff |
| `saef-performance.jpg` | SAEF row | 1600×900 | Strength & conditioning, recovery, or sports science |

Export as JPG, quality around 80, under 400 KB each (the hero can be up to 600 KB).

## How to drop a photo in
**Hero:** in `sidearm/pnf-content.html`, add the image to the hero background div:
```html
<div class="pnf-hero__bg" style="background-image:url('images/photos/hero.jpg')" ...>
```

**Grid photos:** add the background image and the `pnf-ph--filled` class (this hides the placeholder label):
```html
<div class="pnf-ph pnf-ph--filled" style="background-image:url('images/photos/rcif-football.jpg')" role="img" aria-label="Toledo Football">...</div>
```

Then run `python3 scripts/build.py`.

**On SIDEARM:** image paths must be absolute URLs. Upload the images to the SIDEARM media library, then run:
```bash
python3 scripts/build.py --img-base https://<sidearm-image-host>/<folder>/
```
This writes `sidearm/pnf-content.sidearm.html` with every `images/...` path rewritten. Paste that file instead of `pnf-content.html`. Keep the same subfolders (`logos/`, `photos/`) under the base URL, or adjust by hand.
