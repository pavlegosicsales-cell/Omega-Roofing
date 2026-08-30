# Omega Roofing — Project Context

> Gathered 2026-08-30 via Firecrawl (omegaroofing.co) + browser (Facebook, Instagram).
> Firecrawl refuses Meta domains; socials were read through the in-app browser.

## Business
- Name: Omega Roofing (legal entity: **Omega Roofing WA Pty Ltd**)
- Owner / founder: **Tridant Pamatangi**
- Trade / industry: Metal roofing specialists — residential and commercial
- Location: 4 Dampier Road, Mandogalup, WA 6167
- Service area: Perth, Cockburn and surrounding areas (WA)
- Phone: +61 402 763 992
- Email: tridant@omegaroofing.co
- Website: https://omegaroofing.co (live WordPress/Elementor site — this is the rebuild target)
- Hours: Mon–Fri 9:00AM – 6:00PM  *(see Site-Specific Rules — the current site contradicts itself)*
- Facebook: https://www.facebook.com/profile.php?id=61557545137879
- Instagram: https://www.instagram.com/omega.roofing/

## Services
Four services are the current site's structure:
- **Roof Replacement** — durable, weather-resistant replacement roofs, improved curb appeal
- **Roof Installation** — new installs, high-quality materials and craftsmanship
- **Gutter Replacement** — drainage systems that prevent water damage
- **Metal Roof Repair** — leaks, damage and wear; restores integrity, extends lifespan

The Instagram bio lists a slightly wider set — worth confirming with the client whether these are separate service pages:
- Metal roofing and replacements
- **Wall cladding**  ← not on the website
- Gutters and downpipes
- **Maintenance**  ← not on the website

Materials: Colorbond steel roofing is the flagship product, called out by name on the homepage.

## Brand
Sampled from live computed CSS on omegaroofing.co.
- Primary colour: `#113782` (navy blue — top bar, CTA buttons, logo mark)
- Secondary colour: `#1D3327` (deep green — top bar right segment)
- Accent colour: `#C2954E` (gold — section accents)
- Dark / headings: `#101418`
- Body text: `#7A736A` (warm grey)
- Cream / light surfaces: `#F2EEEA`, `#DED8D3`
- Fonts: current site uses **DM Sans**. **The rebuild uses the reference system instead — Outfit (display), Inter (subheads), Noto Sans (body).** See `design-system.md`.
- Logo: `images/logo/omega-logo.png` — circular navy omega monogram, **720×719 PNG** (supplied by the user 2026-08-30). Note: it has a **white background, not transparent** — either key it out or keep the nav bar white. Old 150px version kept as `omega-logo-150px-old.jpg`.
- Tone: premium, confident, craft-led. Existing taglines:
  - "Building trust over your head"
  - "Quality without compromise"
  - "Where craftsmanship meets reliability"

## Design Reference

**The build must copy the design of Diamond Cut Roof Restorations.**

- Live: https://diamond-cut-roof-restorations.vercel.app/
- Repo: https://github.com/pavlegosicsales-cell/Diamond-cut-roof-restorations
- Full source copied to `design-reference/` in this project
- Complete teardown in **`design-system.md`** — tokens, type scale, motion curves, every
  effect, section-by-section structure, and the Omega content mapping

Same structure, same components, same motion, same class names. Only the palette, copy and
imagery change. The reference is plain HTML/CSS/JS with no frameworks, which already matches
Skill 02's build rules, and its `main.js` has the empty `ENDPOINT` constant Skill 03 fills in.

---

## Social Proof
- Facebook: **5,500 followers**, "Not yet rated (1 review)" — no usable star rating
- Instagram: **3,550 followers**
- Years in business: **20+ years of roofing expertise** (per About page)
- Google reviews: **TBC — not found. Ask the client for their Google Business Profile.**
- Key differentiator (their words): *"Specialising in all things metal roofing both commercial and residential. For quality without compromise, call Omega."*

## Images
All downloaded into this project.
- `images/from-site/` — 23 files pulled from omegaroofing.co. Real job photos (Colorbond installs, re-roofs, gutter work), originally Instagram exports.
- `images/from-social/` — 17 files copied from `~/Desktop/Omega Roofing images/` (13 photos + 4 videos from Facebook/Instagram). **77MB — highest quality source, use these first.**
- `images/stock/` — 4 Unsplash stock photos the current site uses. **Do not reuse.** Replace with real job photos.
- `images/logo/omega-logo.jpg` — current logo, low resolution.
- **4 videos** (`.mp4`) sit in `images/from-social/`. The reference site has no video section — a muted autoplay hero video would be a real upgrade over it.
- `images/reference/` — empty. Drop screenshots or design references here before the build.
- `design-reference/images/logo.png` — Diamond Cut's logo, for size/placement comparison only.

## Target Audience
Perth homeowners in Cockburn and surrounding southern suburbs needing a re-roof, plus commercial and industrial clients wanting metal roofing. Positioned at the quality end, not the cheapest — the copy sells craftsmanship and longevity rather than price.

## Site-Specific Rules

**Hard requirements**
- Phone `+61 402 763 992` in the header, click-to-call on mobile
- Footer must credit **Omega Roofing WA Pty Ltd**
- Colorbond named on the homepage — it's the flagship product
- Keep Privacy Policy and Terms of Service pages
- Keep the four service pages; each needs its own page
- Contact form must include a service-picker matching the service list

**Hard bans**
- **No stock photos.** The current site leans on Unsplash — the client has plenty of real job photography.
- No star rating or review-count claims until the client supplies a real Google Business Profile.

**Problems in the current site to fix in the rebuild**
- Opening hours contradict themselves: header says Mon–Fri 9:00AM–6:00PM, footer says Mon–Fri 3:00PM–6:00PM. **Confirm the correct hours with the client.**
- The homepage services grid repeats the same four services three times over.
- Footer service links point to `/roof-replacement/` etc., but the real pages live at `/services/roof-replacement/` — every footer service link is broken.
- The `/service-areas/` page renders completely empty — header and footer only, no content.
- The "Get Professional Services" phone icon is hot-linked from an unrelated third-party domain (`chivatoswoodfloors.com`) and its `tel:` link points at a US number, `979 337-2185`, not Omega's.
- Email casing is inconsistent (`Tridant@` vs `tridant@`).

## Open Questions for the Client
1. Correct opening hours — 9–6 or 3–6?
2. Google Business Profile URL, for real reviews?
3. Wall cladding and maintenance — do those get their own service pages?
4. ~~High-resolution logo~~ — **received.** Still worth asking for a transparent-background or vector version.
5. Keep the blog? It exists but wasn't reviewed in this pass.
6. Is `4 Dampier Road, Mandogalup` a public address or a home base that should stay off the site?
7. Does Omega offer a **warranty**? The reference design has a whole warranty section. Do not invent terms.
8. Any **flyers or print material**? You mentioned some — none have landed in the folder yet.
