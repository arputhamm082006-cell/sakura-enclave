# Sakura Enclave — Japan in Chennai

A single-page, scroll-driven landing page for a Japanese-inspired apartment community in
Perungudi, Chennai. Full HTML + DOM/CSS + a live Three.js world (temple courtyard, vermilion
moon, lantern court, drifting maple leaves) with a day and a night theme. No build step, no
framework, no CDN dependencies.

![Hero](screenshots/hero.jpg)

## Run it

Any static file server works:

```bash
python -m http.server 5178
# then open http://127.0.0.1:5178/
```

Deploy by uploading `index.html` and `assets/` to any static host (Netlify, Cloudflare Pages,
S3, nginx, GitHub Pages). Nothing needs compiling.

## What is on the page

| Chapter | Section id | Content |
| --- | --- | --- |
| 00 | `#hero` | "Where stillness becomes home" + live temple scene + preview window |
| 01 | `#gate` | The arrival: burnt-cedar gate, 4.2 acres, 186 residences, 2–4 BHK, 2028 |
| 02 | `#pathways` | The interiors: hall, dining and bedroom (photo cards with a cloth effect) |
| 03 | `#lessons` | Five plans with sizes and indicative prices (2 BHK → 4 BHK penthouse) |
| 04 | `#eternity` | The address: Perungudi, Rajiv Gandhi Salai, with a walkthrough CTA |
| — | `footer` | Project statement, address, plan index, contact, RERA line |

The scene, camera rig, shaders, foreground cut-outs, reveal motion, cursor, chapter rail and
mobile menu are all the authored ThreeUI engine. The day/night layer is added on top, and the
copy, brand and identity are the Chennai project.

The page has a day and a night theme. The **Day / Night** button in the navigation switches
the palette and the live scene (sky, fog, lights, bloom) together. Day is the default. The
choice is saved in `localStorage` under `sakura-theme`.

## Placeholders to replace before launch

These are deliberately obvious so nobody ships them by accident:

- `hello@sakuraenclave.in` — enquiry email (footer + CTA `mailto:`)
- `+91 44 0000 0000` — sales line (footer `tel:`)
- `RERA TN/29/Building/____/2026` — replace with the registered TNRERA number; the footer
  currently says registration is applied for
- Plan sizes, prices and the developer name "Kokoro Living" are illustrative
- Interior card photos were downloaded from user-supplied links: iStock photo 177335852 (hall),
  an Airbnb listing photo (dining), and Dreamstime photo 340157691 (bedroom). They are saved
  locally in `assets/generated/` (`hall-living.webp`, `dining-hall.webp`, `bedroom-master.webp`,
  `hall-wide.webp`). These are copyrighted images — replace them with the agency's own photos or
  buy a licence before launch
- The CTA opens the visitor's mail client. Swap the `href` for a form, WhatsApp link or CRM
  endpoint when the agency has one.

Pricing was set against the Dec 2026 Perungudi market (≈₹11,250/sq ft typical, 3 BHK
₹1.4–2.45 Cr), with a premium for the Japanese specification: ₹13,700–14,800/sq ft.

## Source provenance

Built from the exact ThreeUI **Kage** landing-page source, not from its appearance:

- Canonical document: `https://threeui.com/landing-pages/kage.html`
- Registry bundle: `https://threeui.com/source-code/kage-landing-page.json`
- Registration id: `kage-landing-page`, revision cited by the brief: `SHA-256 c8e06b90397a`

Unmodified upstream files are kept in `source/`:

| File | Registry status |
| --- | --- |
| `source/threeui/src/shaders/landing-pages/LandingPages.tsx` | hash matches |
| `source/threeui/src/shaders/landing-pages/pageTypography.ts` | hash matches |
| `source/threeui/src/shaders/landing-pages/pageRecipes.ts` | hash matches |
| `source/threeui/src/shaders/landing-pages/LandingPageFrame.tsx` | hash matches |
| `source/threeui/src/shaders/threeui.css` | hash matches |
| `source/kage-original.html` | **live revision differs from the registered hash** |
| `assets/fonts.css` | **live revision differs** (and was rewritten to relative font URLs) |
| `assets/three.min.js` | hash matches |
| 10 cut-outs under `assets/foreground/png/` | every hash and byte count matches |

### About the two hash mismatches

The brief pins `kage.html` at `c8e06b90…` (243,963 bytes) and `fonts.css` at `985f85a9…`
(99,356 bytes). The current live site serves `kage.html` at 246,682 bytes and a 1,995-byte
`fonts.css`; neither is retrievable at the pinned revision, and no alternate URL in the
registry serves them. The page here is therefore built from the **current canonical document**
(4,822 lines, complete and self-contained) — a later revision of the same authored file. Every
other registered file, and all 14 binary assets, match the brief byte-for-byte.

`fonts.css` additionally no longer points at the Supabase CDN: the seven WOFF2 files are
self-hosted in `assets/fonts/` so typography survives without third-party requests.

## Changes made to the upstream page

1. **Identity and copy** — brand `SAKURA / JAPAN IN CHENNAI`, hero, nav, four chapters, five
   plans (labelled 2 BHK, 3 BHK, 3 BHK + Study, 4 BHK, 4 BHK Penthouse), address, footer,
   preloader text, the 3D wordmark (`KAGE` → `CHENNAI`) and the chapter rail labels. All
   visible copy is in English; there is no Japanese script on the page.
2. **Interior cards** — the three garden cards in the Interiors chapter now show the hall,
   dining hall and master bedroom photos. The old garden previews are kept in
   `source/original-previews/`.
3. **Day/night theme** — a Day / Night button in the navigation switches the CSS palette and
   the WebGL scene together. Day is the default; the choice is stored in `sakura-theme`.
4. **Assets localised** — all foreground cut-outs load from `assets/foreground/png/` instead of
   the ThreeUI Supabase bucket, so the page is self-contained and CORS-clean.
5. **Fonts self-hosted** as above.
6. **Two small layout repairs** for the longer copy: the hero preview caption no longer wraps,
   and the footer's address/RERA line spans the full manifesto row instead of being squeezed
   into the 70 px mark column.
7. Everything else — geometry, post-processing, scroll-to-camera mapping, reveal and hover
   choreography, responsive rules, `?shot=N` review mode — is unchanged.

## Verification

Checked in headless Chrome at 1440×900 and 390×844, plus a live preview server:

- WebGL scene builds and renders (no `no-webgl` fallback), preloader completes at 100 %
- All foreground cut-outs and interior photos load; fonts load (Onest 300/400/500, NotoJP, Wordmark)
- Day/Night button switches palette and scene, and the choice survives a reload
- Nav links scroll and light the matching rail dot; rail dots jump to sections
- Hero preview window navigates to the interiors chapter
- Mobile burger opens the nav sheet, closes on link tap
- CTA resolves to the intended `mailto:`

![Interiors](screenshots/gardens.jpg)

![Residences](screenshots/residences.jpg)

![Address](screenshots/address.jpg)

![Footer](screenshots/footer.jpg)

![Mobile](screenshots/mobile-hero.jpg)
