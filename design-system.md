# Design System — sourced from Diamond Cut Roof Restorations

**Reference site:** https://diamond-cut-roof-restorations.vercel.app/
**Source repo:** https://github.com/pavlegosicsales-cell/Diamond-cut-roof-restorations
**Full source copied to:** `design-reference/` (index, contact, privacy, styles.css, main.js)
**Analysed:** 2026-08-30 — from the actual repo source, not a scrape. Everything below is **confirmed from source**.

> Build instruction for Skill 02: match this system exactly. Same structure, same
> components, same motion, same class names. Only the palette, copy and imagery change.

## Tech Stack

| Technology | Evidence | Purpose |
|---|---|---|
| Plain static HTML5 | 3 hand-written `.html` files | No framework, no build step |
| Vanilla CSS | Single `styles.css`, 47KB, custom properties in `:root` | Entire design system |
| Vanilla JS | Single `main.js`, 17KB, one IIFE | All behaviour — no libraries |
| Google Fonts | Outfit, Noto Sans, Inter | Type system |

No GSAP, no Lenis, no jQuery, no CSS framework. Smooth scroll is hand-rolled. This matches Skill 02's "no frameworks, no libraries" rule.

## Design Tokens

Diamond Cut's palette was sampled from its logo. **Do the same for Omega** — its logo is
navy `#113782`, so the structure transfers directly. Keep the token *names*, re-point the values.

| Token | Diamond Cut | Role | Omega equivalent |
|---|---|---|---|
| `--ink` | `#10202B` | Headings | `#101418` |
| `--accent` | `#116A8C` | Primary CTA, icons on light | `#113782` (logo navy) |
| `--accent-deep` | `#0C5470` | Button hover | darker navy |
| `--accent-light` | `#33B4DC` | Accents on dark sections | lighter blue |
| `--accent-pale` | `#7FD3EC` | Highlights | pale blue |
| `--muted` | `#55636D` | Body copy | `#7A736A` (Omega's warm grey) |
| `--wash` | `#EDF4F8` | Pale section background | pale tint of navy |
| `--deep` | `#0E2A3A` | Dark section background | deep navy |
| `--deep-2` | `#173D51` | Raised card on dark | — |

Omega also has a deep green `#1D3327` and gold `#C2954E` from its current site. **Skill 02's
rule is one primary CTA colour** — navy is it. Gold is available as a sparing accent at most.

### Type
| Role | Family | Weight | Size |
|---|---|---|---|
| Display (h1) | Outfit | 600 | `clamp(40px, 7vw, 100px)`, uppercase |
| h2 | Outfit | 700 | `clamp(28px, 4vw, 50px)`, uppercase |
| h3 | Inter | 700 | `clamp(21px, 2.2vw, 26px)` |
| h4 | Inter | 700 | `clamp(23px, 3vw, 36px)`, uppercase |
| Body | Noto Sans | 400 | 16px / 1.6, `letter-spacing: -.02em` |

Everything fluid via `clamp()`. Negative letter-spacing throughout (`-.02em` display, `-.04em` h3/h4).

### Rhythm & shape
`--section-y: 100px` · `--container: 1350px` · `--gutter: 20px` · `--gap: 50px`
Radii: `10 / 15 / 20 / 999px`

### Motion
```
--ease-out:   cubic-bezier(.22, 1, .36, 1)
--spring:     cubic-bezier(.16, 1, .3, 1)
--ease-hover: cubic-bezier(.19, 1, .22, 1)   /* service rows */
--dur-hover:  .85s                            /* deliberately slow */
```

## Effects

| Effect | Implementation | Cloneable? |
|---|---|---|
| Smooth scroll | Hand-rolled lerp, `EASE = 0.095`, rAF loop, `window.scrollTo`. Fine-pointer only; `?nosmooth=1` disables | Yes — copy verbatim |
| Word-by-word heading reveal | `[data-split]` walks text nodes, wraps each word in a span, IntersectionObserver staggers them in. Optional `data-split-blur` | Yes — copy verbatim |
| Scroll reveal | `[data-reveal]` + IntersectionObserver adds `.is-in`, CSS transitions | Yes |
| Sticky nav | `.nav` goes solid on scroll via class toggle | Yes |
| FAQ accordion | `.faq-q` toggles `.is-open`, closes siblings | Yes |
| 5-step wizard | Fieldsets `.wiz-step`, progress dots, per-step validation, choice buttons with auto-advance (220ms), summary screen | Yes |
| Reduced motion | `prefers-reduced-motion` short-circuits smooth scroll and reveals — all content shows immediately | Yes — keep it |

## Page Structure (index.html)

Alternating `.sec-white` / `.sec-wash` / `.sec-deep` bands — that alternation is what stops it
reading as a generic AI layout.

1. `.hero` — full-bleed bg image, headline, thumbnail, copy
2. `.sec-white #about` — overview + stat row
3. `.sec-wash` — feature grid
4. `.sec-white #services` — split photo + `.service-row` list with slow hover
5. `.sec-deep #work` — projects on dark navy
6. `.sec-wash #warranty` — warranty cards
7. `.sec-white #process` — numbered steps
8. `.sec-wash #testimonials` — quotes + photo
9. `.sec-white #faq` — accordion + photo
10. `.sec-wash` — closing CTA
11. `.footer` — CTA row, brand, callback form, columns, socials

## Omega Content Mapping

| Diamond Cut section | Omega content |
|---|---|
| Hero | "Quality without compromise" / "Building trust over your head" |
| About + stats | Tridant Pamatangi, **20+ years**, Perth/Cockburn |
| Services (4 rows) | Roof Replacement · Roof Installation · Gutter Replacement · Metal Roof Repair |
| Work / projects | Real Colorbond job photos from `images/from-social/` |
| Warranty | **TBC — ask the client. Do not invent warranty terms.** |
| Process | TBC — quote → schedule → install → sign-off |
| Testimonials | **BLOCKED — no real reviews exist. See context.md.** |
| FAQ | Colorbond, metal roofing, Perth-specific |

## Assets

- **Logo:** `images/logo/omega-logo.png` — 720×719 navy omega mark. Diamond Cut's nav logo sits on a
  transparent-friendly bar; Omega's PNG has a **white background**, so either key it out or place it
  on a white nav. Worth flagging to the client.
- **Photography:** `images/from-social/` (77MB, highest quality) then `images/from-site/`.
- **Video:** 4 `.mp4` files in `images/from-social/` — Diamond Cut has no video section, so a
  muted autoplay hero video would be a genuine upgrade over the reference.
- **Do not use** `images/stock/`.

## Notes

- `main.js` line 8: `const ENDPOINT = '';` — left empty on purpose, filled by **Skill 03**. Until then
  the form logs its payload instead of posting, so it stays testable.
- Accessibility is already handled: skip link, `.sr-only`, `:focus-visible` rings, `aria-label`s,
  reduced-motion support. Carry all of it across.
- `design-reference/diamond-cut-context.md` is Diamond Cut's own context.md — useful as a worked
  example of what a finished context file looks like.

---

# Build log — 30 August 2026

The site is **built** at the project root: `index.html`, `contact.html`, `privacy.html`,
`styles.css`, `main.js`, plus web-ready assets in `images/`.

## What was carried over verbatim
`main.js` and `styles.css` are the reference files with brand values swapped — same lerp
smooth scroll, word-split headings, reveal system, FAQ accordion and 5-step wizard.

## What changed
- **Palette** re-pointed to the Omega logo navy. `--accent: #113782` (11.1:1 on white),
  `--accent-light: #5B8AD9` (4.74:1 on `--deep`), `--muted: #7A736A` (4.68:1 on white).
  All pass WCAG AA.
- **New component `.reel-grid`** — the four supplied videos are 9:16 phone footage, so they
  got a vertical strip built around that shape instead of being letterboxed into a landscape
  hero. Plays only while on screen, poster frame only under `prefers-reduced-motion`.
- **Testimonials replaced.** See below.
- **FAQ** rewritten for metal roofing, and a fifth item added on commercial work.
- **Warranty section** became "Why Omega" — Omega has no stated warranty, so the slot sells
  experience and the free quote instead of inventing terms.

## Assets
- 20 photos resized and re-compressed from the raw sets. Unsplash stock is **not used**.
- Logo keyed off its white background to transparent, plus a white variant for the dark
  footer and a favicon.
- 3 of 4 videos trimmed to 12s, cropped to 480x854, H.264 CRF 30: **78MB down to 3MB**.
  The fourth was letterboxed with black bars and was left out.

## Testimonials — deliberately not invented
Facebook shows "Not yet rated (1 review)" and no Google Business Profile was found, so there
is no real review copy. Inventing customer names and star ratings for a live business would
mislead actual Perth homeowners, so the slot was rebuilt as a "Following" section using
verifiable material: the real follower counts, the founder's own words from the Facebook
intro, and real job photography. The markup keeps the `.testi-grid` anatomy, so dropping in
genuine quotes later is a content edit, not a rebuild. An HTML comment in `index.html` marks
the block.

## Verified
- Every `src`/`href` resolves; no broken images.
- No leftover Diamond Cut strings. One real bug caught: `main.js` error copy still told users
  to call Diamond Cut's number.
- No horizontal overflow at 1280px or 375px; all grids collapse to one column on mobile.
- Wizard drives through all 5 steps and emits a correct payload.

## Not verified visually
The in-app preview pane never fires `IntersectionObserver` and blanks out once scrolled.
Confirmed this is the pane, not the code: the **live** Diamond Cut site shows the same
(0 of 35 elements revealed). Mid-page sections were checked geometrically instead. Worth a
look in a real browser before it goes live.

## Still open for the client
1. **Opening hours** — header said 9-6, footer said 3-6. `contact.html` uses 9-6 with a
   `TODO CONFIRM` comment on it.
2. Google Business Profile, so real reviews can replace the Following section.
3. Does Omega offer a warranty? If so the "Why Omega" cards can go back to warranty terms.
4. A vector or transparent-background logo. The keyed PNG is good but 512px is the ceiling.
5. Confirm whether the Mandogalup address should be public.
