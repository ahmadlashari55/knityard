# KnitYard — Free Knitting & Crochet Calculators

**Live:** https://ahmadlashari55.github.io/knityard/

Four free browser-based calculators for knitters and crocheters: a blanket yarn calculator, a yarn weight converter, a gauge converter and a beanie size calculator, plus a blanket size chart. No sign-up, no uploads — everything runs in your browser. Static HTML/CSS/JS, hosted free on GitHub Pages, MIT licensed.

## Tools

- **Blanket Yarn Calculator** (`blanket-yarn-calculator.html`) — how much yarn a blanket needs, from its size, yarn weight and stitch type, with skein counts.
- **Yarn Weight Converter** (`yarn-weight-converter.html`) — substitute between yarn weights (CYC 0–7), with a wraps-per-inch (WPI) finder and the full CYC chart.
- **Gauge Converter** (`gauge-converter.html`) — rescale stitch and row counts when your swatch gauge differs from a pattern.
- **Beanie Size Calculator** (`beanie-size-calculator.html`) — cast-on counts and sizing by head circumference.
- **Crochet Blanket Size Chart** (`crochet-blanket-size-chart.html`) — common blanket sizes from baby to king.

Plus `about.html`, `contact.html` and `privacy.html`.

## Screenshots

![KnitYard homepage](screenshots/homepage.png)

![Blanket Yarn Calculator](screenshots/blanket-yarn-calculator.png)

## The yarn maths (verified against published sources, 10 Dec 2026)

Blanket calculator: `yards to buy = W × L × rate × weight multiplier × 1.10`

- Crochet rates (worsted yd/sq in, measured by unravelling worsted swatches): sc 0.832, hdc 0.731, dc 0.686 — source: LTK Cuties yarn calculator methodology (ltkcuties.com/tools/yarn-calculator.html). Cross-check: a second independent calculator (crochetgraph.com) gives 1.08 / 0.94 / 0.79 yd/sq in for the same throw — about 25–30% higher. Our rates are the conservative (lower) set; the pages state that published models disagree by ~10–30%.
- Knit stockinette (worsted): 0.28 yd/sq in — source: EverydayCalcPro worked example (50 × 60 in throw = 840 yd before buffer).
- Weight multipliers (from CYC gauge midpoints): super fine 2.12, fine 1.44, DK 1.16, worsted 1.00, bulky 0.76, super bulky 0.64 — source: LTK Cuties.
- Default skein yards per 100 g (midpoints of CYC typical ranges): fingering 400, sport 315, DK 250, worsted 190, bulky 130, super bulky 78. You can override with your yarn label value.
- Blanket sizes (Lion Brand guide): Baby 30×36, Crib 36×52, Throw 50×65, Twin 68×86, Queen 86×94, King 104×100+. No official standard exists (CYC does not publish blanket sizes) — stated on the pages; other sources use throw 50×60 and queen 90×100.
- CYC table (weights, WPI, gauge, hooks, needles): Craft Yarn Council Standard Yarn Weight System (yarnstandards.com). "Typical yards per 100 g" is NOT part of the official CYC standard — it is the usual retailer range; the pages say so.

## Honest limitations

- The crochet rates come from ONE published swatch-measurement source (LTK Cuties); a second source (CrochetGraph) is ~25–30% higher. The pages disclose this disagreement. A kitchen-scale swatch test would settle it but was not done.
- The knit rate (0.28) comes from ONE worked example (EverydayCalcPro).
- Results are estimates to plan a project — always swatch before starting, as yarn and tension vary.

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Tech

Plain HTML, CSS and vanilla JavaScript. No frameworks, no external fonts or images, no tracking. English only.

## License

MIT — see [LICENSE](LICENSE).

Made by Muhammad Ahmad Raza, Rahim Yar Khan, Pakistan.
