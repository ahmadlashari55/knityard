# KnitYard — Tier-1 knit/crochet calculators (v1, local only)

**Status:** built 10 Dec 2026, LOCAL ONLY. No GitHub repo created, nothing pushed,
nothing submitted to Search Console. Awaiting the user's site-name choice and
approval to create the repo and push.

**Site name (placeholder, user to confirm):** KnitYard — built with this name
throughout. Live URL: https://ahmadlashari55.github.io/knityard/ (placeholder base replaced 10 Dec 2026 before first push).
(includes sitemap.xml and the JSON-LD on index.html).

## Name options (checked by web search, 10 Dec 2026)
1. **KnitYard** — no existing brand found. Covers knitting + crochet. (Used in build.)
2. **CrochetYard** — no existing brand found. Crochet-focused; narrower if knitting tools are added later.
3. **YarnLoop** — no exact match found ("The Crochet Loop" / "Loop & Stitch" are different names, mild collision risk).
Rejected: **YarnCalc** (UtilsWorld uses /yarncalc/, yarncalculator.com exists),
**YarnYard** (YarnYardCalc exists), **CrochetCalc** (crochetcalc.com is a direct competitor).
Note: search check only — NOT a trademark or domain-availability check. Check the
domain before buying.

## Pages (8)
- `index.html` — homepage, H1 "Free Yarn Calculators for Knitters & Crocheters"
- `blanket-yarn-calculator.html` — Tool 1: blanket yarn (size presets, weight, stitch)
- `yarn-weight-converter.html` — Tool 2: CYC 0–7 converter + WPI finder + full chart
- `gauge-converter.html` — Tool 3: swatch → stitches/rows
- `crochet-blanket-size-chart.html` — article, targets "crochet blanket size chart"
- `about.html`, `contact.html`, `privacy.html`
- `style.css` (shared, no external fonts/images), `sitemap.xml`

## The yarn maths (all verified against published sources, 10 Dec 2026)
Blanket calculator: `yards to buy = W × L × rate × weight multiplier × 1.10`
- Crochet rates (worsted yd/sq in, measured by unravelling worsted swatches):
  sc 0.832, hdc 0.731, dc 0.686 — source: LTK Cuties yarn calculator methodology
  (ltkcuties.com/tools/yarn-calculator.html). Cross-check: a second independent
  calculator (crochetgraph.com) gives 1.08 / 0.94 / 0.79 yd/sq in for the same
  throw — about 25–30% higher. Our rates are the conservative (lower) set; the
  pages state that published models disagree by ~10–30%.
- Knit stockinette (worsted): 0.28 yd/sq in — source: EverydayCalcPro worked
  example (50 × 60 in throw = 840 yd before buffer).
- Weight multipliers (from CYC gauge midpoints): super fine 2.12, fine 1.44,
  DK 1.16, worsted 1.00, bulky 0.76, super bulky 0.64 — source: LTK Cuties.
- Default skein yards per 100 g (midpoints of CYC typical ranges): fingering 400,
  sport 315, DK 250, worsted 190, bulky 130, super bulky 78. User can override
  with the label value.
- Blanket sizes (Lion Brand guide): Baby 30×36, Crib 36×52, Throw 50×65,
  Twin 68×86, Queen 86×94, King 104×100+. No official standard exists (CYC does
  not publish blanket sizes) — stated on the pages; other sources use throw
  50×60 and queen 90×100.
- CYC table (weights, WPI, gauge, hooks, needles): Craft Yarn Council Standard
  Yarn Weight System (yarnstandards.com). "Typical yards per 100 g" is NOT part
  of the official CYC standard — it is the usual retailer range; pages say so.

## Figures NOT verified / open items
- The crochet rates come from ONE published swatch-measurement source (LTK
  Cuties); a second source (CrochetGraph) is ~25–30% higher. The pages disclose
  this disagreement. A kitchen-scale swatch test would settle it but was not done.
- The knit rate (0.28) comes from ONE worked example (EverydayCalcPro).
- Contact email `ahmadrazalashari5@gmail.com` is a placeholder — must be replaced
  with a real address (or removed) before launch.
- Sitemap URLs use `https://ahmadlashari55.github.io/knityard/` as a placeholder — must be
  updated to the real repo URL after the name/repo decision.
- No affiliate links (none yet — no accounts). No images (speed).

## SEO checks done at build
- Every page: title ≤ 60 chars, meta description 120–160 chars, one H1.
  (Verified by script — see verification output in the build report.)
- English only, no Roman Urdu anywhere on the site.

## Next steps (need the user)
1. Pick the site name (KnitYard / CrochetYard / YarnLoop / other).
2. Approve creating GitHub repo `knityard` (or chosen name) and pushing these files.
3. After push: submit sitemap to Google Search Console + Bing Webmaster Tools.
4. Replace placeholder contact email before or right after launch.
