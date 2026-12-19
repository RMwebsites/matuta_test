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
