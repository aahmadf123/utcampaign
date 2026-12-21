# utcampaign: Pursuing the Next Frontier
Toledo Athletics campaign site for the **Rocket Championship Investment Fund (RCIF)** and the **Rocket Student-Athlete Excellence Fund**. Gifts of $25K or more qualify for the 1923 Society.

**Design:** a photo-led editorial layout built around real 2026 Rocket photography, in Toledo navy and gold. Headlines are set in Big Shoulders Display and text in Public Sans. A sticky nav bar carries the Toledo wordmark, section links and a **Give** button. On tablets and phones the links collapse into a native `<details>` menu, so there is no JavaScript. Alignment changes from section to section on purpose:
- left-aligned hero
- right-aligned "This season" heading over an asymmetric photo mosaic
- centered quote, fund intro, comparison table and FAQ
- mirrored fund sections

The only motion is a hero image settle on load, which switches off for reduced-motion users.

## Files
| File | Purpose |
|---|---|
| `sidearm/pnf-styles.css` | **PROD:** paste into the SIDEARM feature page **CSS** box. Source of truth. |
| `sidearm/pnf-content.html` | **PROD:** paste into the SIDEARM feature page **HTML** box (no CSS, no scripts). Source of truth. |
| `index.html` | **UAT:** standalone page for GitHub Pages. **Built file; do not edit.** |
| `scripts/build.py` | Combines the two SIDEARM files into `index.html` (and optionally a SIDEARM copy with absolute image URLs). |
| `images/` | Logos (as supplied), favicon/share icons, and the 2026 photos with credits. See `images/README.md` and `images/photos/CREDITS.md`. |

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
- The nav bar is `position: sticky` inside the page. If the SIDEARM site header is also sticky, set `--pnf-nav-top` on `#pnf.pnf` to that header's height so the two stack.
- Favicon: SIDEARM sets the favicon site-wide, so the icons in `images/icons/` are only used by the GitHub Pages build.
- Fonts (Big Shoulders Display / Public Sans) load via the `@import` at the top of the CSS. If SIDEARM strips `@import`, add this to the page head instead:
  `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,700;0,800;1,700;1,800;1,900&family=Big+Shoulders+Display:wght@700;800;900&family=Public+Sans:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap">`
- Images must be absolute URLs on SIDEARM. See `images/README.md` and `build.py --img-base`.

## Open items before launch (search the HTML for these markers)
- [ ] `TODO: link`: giving form URLs for the RCIF, the Excellence Fund, and online/pledge/monthly giving. Until they exist, these buttons scroll to the contact card. (The 1923 Society button links to utfoundation.org/give/1923society.)
- [x] Contact details: Athletic Development Office, 419.530.2510 / 419.530.4183, rocketsathleticdevelopment@utoledo.edu, 2801 W. Bancroft St. MS 302 (optional: add a named staff contact)
- [x] Social links verified Nov 30, 2026: X @ToledoRockets, Facebook /UTRockets, Instagram/TikTok/YouTube @utrockets
- [ ] **RCIF logo**: replace the dashed "RCIF logo coming soon" slot
- [ ] **Photo permission:** Toledo Athletics to confirm campaign use of the 12 photos, including the two new MAC Championship photos (`images/photos/CREDITS.md`)
- [ ] Optional: academic, nutrition and performance photos for the Excellence Fund section (`images/README.md`)
- [ ] `COPY: review`: "This season" facts (taken from official Nov. 2026 story headlines)
- [ ] Make `og:image` absolute once the final URL is known (`scripts/build.py`)
- [ ] `COPY: review`: connective copy (hero, "Why now", compare, FAQ, final CTA), and the AD quote and name
- [ ] **Verify 1923 Society stats** (200+ members, $15M+ commitments, from UToledo News, Aug 2026)
- [ ] Compliance review of the FAQ answers (NIL / tax-deductibility wording)
- [ ] Original transparent PNG/SVG of the For Toledo shield
