# utcampaign: Pursuing the Next Frontier
Toledo Athletics campaign site for the **Rocket Championship Investment Fund (RCIF)** and the **Rocket Student-Athlete Excellence Fund**. Gifts of $25K or more qualify for the 1923 Society.

**Design concept: Mission / Launch.** A deep-space starfield, a gold trajectory spine with numbered "stage" markers, orbit rings, and HUD-style mono labels. This is deliberately distinct from the Champions Complex site. All of it is CSS only, and the animations switch off for visitors with reduced-motion settings.

## Files
| File | Purpose |
|---|---|
| `sidearm/pnf-styles.css` | **PROD:** paste into the SIDEARM feature page **CSS** box. Source of truth. |
| `sidearm/pnf-content.html` | **PROD:** paste into the SIDEARM feature page **HTML** box (no CSS, no scripts). Source of truth. |
| `index.html` | **UAT:** standalone page for GitHub Pages. **Built file; do not edit.** |
| `scripts/build.py` | Combines the two SIDEARM files into `index.html` (and optionally a SIDEARM copy with absolute image URLs). |
| `images/` | Logos (as supplied) plus the photo shot list. See `images/README.md`. |

## Workflow
1. Edit `sidearm/pnf-content.html` and/or `sidearm/pnf-styles.css`.
2. Run the build:
   ```bash
   python3 scripts/build.py
   ```
3. Commit and push. GitHub Pages updates the UAT link to share with Athletic Development.
4. When approved, copy the two `sidearm/` files into the SIDEARM feature page (dev first, then prod).

### GitHub Pages (UAT) setup
Repo **Settings → Pages → Build and deployment → Deploy from a branch**, then pick the branch and the `/ (root)` folder.
The URL will be `https://<user>.github.io/utcampaign/`. The page carries `noindex`, so it stays out of search results.

### SIDEARM notes
- Everything is wrapped in `<div id="pnf" class="pnf">`, and every CSS rule is scoped to `#pnf`. Site styles can't break the page, and the page can't affect the site header or footer. This was tested against hostile global styles.
- There is no JavaScript. The FAQ uses native `<details>`, and the mobile "Give" bar is CSS `position: sticky`.
- Fonts (Barlow / Barlow Condensed / IBM Plex Mono) load via the `@import` at the top of the CSS. If SIDEARM strips `@import`, add this to the page head instead:
  `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,700;0,800;1,700;1,800&family=Barlow:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap">`
- Images must be absolute URLs on SIDEARM. See `images/README.md` and `build.py --img-base`.

## Open items before launch (search the HTML for these markers)
- [ ] `TODO: link`: giving URLs for RCIF, the Excellence Fund, the 1923 Society, online/pledge/monthly giving
- [ ] `TODO: contact details`: name, title, phone and email in the final contact card
- [ ] **RCIF logo**: replace the dashed "RCIF logo coming soon" slot
- [ ] `PHOTO:`: 8 photos (shot list in `images/README.md`)
- [ ] `COPY: review`: connective copy (hero, "Why now", compare, FAQ, final CTA), and the AD quote and name
- [ ] **Verify 1923 Society stats** (200+ members, $15M+ commitments, from UToledo News, Aug 2026)
- [ ] Compliance review of the FAQ answers (NIL / tax-deductibility wording)
- [ ] Original transparent PNG/SVG of the For Toledo shield
