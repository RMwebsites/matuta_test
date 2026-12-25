---
name: Matuta — Quitandeira Mineira — design system
based_on: Oura (structure) DESIGN.md (https://getdesign.md/oura/design-md)
colors:
  primary: #B5532F (terracotta)
  primary-active: #953F21
  yellow: #E0A526
  canvas: #FDF7EC
  paper: #FFFCF5
  ink: #2E2418
  margin: #E7A48C (notebook margin line)
typography: Young Serif (display) + Nunito (body) + Caveat (handwritten notes, sparingly)
---

## Concept
**O caderno das avós** — the product list sits on a ruled notebook page with a red margin line; taped handwritten notes on the hero photo; a filling picker writes the order in handwriting; 'novo capítulo' reopening ribbon and card. Live open/closed status.

## Kept from Oura
Warm paper canvas, serif for feeling, pills, colour-blocked bands, long silences.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Tile red #C0391B · sunflower #FFB800 · Minas green #0F4D2E · white, blue-ruled notebook. No beige, cream or pastel backgrounds.
- **Typography:** Shrikhand (hand-painted sign) + Bricolage Grotesque + Caveat (notes).
- **Slogan policy:** only the client's own words from Instagram. Real bio slogan verbatim: "Senta, se acomoda, à vontade, tá em casa, toma um copo." Hours updated from bio (Ter–Qui 10–18, Sex–Sáb 10–21).
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — Instagram colours, current
- **Palette (from @ma.tuta):** burnt orange #B0561F (logo #BB6023, darkened for AA) · navy #092F54 (highlight "Mineirês") · yellow #F8CB00 · pink #EE8FA0 / tape #F5B3BE (the M in the logo) · white. Replaces tile red + forest green.
- Typography, layout and slogan policy unchanged from v3.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; motion.js v6 (rAF nav, diffed word reveal, force3D, scrub .4 parallax, layers released after reveals).

## Instagram match (25 Dec 2026), current
Poster look of the feed: yellow #F6C70A, navy #0B2F6B, red, stripes, pink from the logo. Bangers + Bricolage Grotesque.
