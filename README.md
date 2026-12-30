# CompoundSeed — DCA & Compound Interest Growth Calculator

Global (English) DCA + compound growth simulator: lump sum, weekly/biweekly/monthly contributions, editable annual return, compounding frequency, dividend reinvestment toggle, inflation-adjusted view, year-by-year chart & table, CSV.
Live: https://koreansumilim.github.io/dca-compound-calc/

## Features

- **Inputs**: starting lump sum, recurring contribution, frequency (Weekly 52× / Every 2 weeks 26× / Monthly 12×), editable annual return (default 8%), years slider 1–40, compounding (Monthly 12 / Quarterly 4 / Weekly 52 / Daily 365 / Annually 1), **Dividend reinvestment (DRIP)** toggle + dividend yield (used when DRIP is off), inflation %
- **Results**: projected balance, total contributed, investment growth, **in today's dollars** (inflation-adjusted), effective annual rate, "× your money" badge
- **Year-by-year stacked SVG chart** (contributions + growth bars, dashed today's-dollars line) and **table** (20 rows by default) with totals footer
- **CSV export** (`compoundseed-dca-growth.csv`), copy summary, reset, localStorage save (`compoundseed.v1.state`)
- **Monetization**: own product card **ShopWidget Pack $12** (`https://standby76.gumroad.com/l/shop-widgets-pack`), **vidIQ affiliate editor tip inset** (`https://vidiq.com/tubeledger`, `rel="sponsored noopener"`, 11px gray disclosure). No Coupang banners, no AdSense.
- GoatCounter `koreansumilim`, a2hs (`a2hs-lang="en"`), manifest/icons, OG 1200×630, JSON-LD WebApplication + FAQPage 8 Q&A, robots.txt, sitemap.xml, `.nojekyll`

## Math (see "Formulas & assumptions" on page)

- Periodic growth rate `g = (1 + r/m)^(m/f) − 1` (r annual return, m compounding/yr, f contributions/yr)
- Each period: balance × (1 + g), then contribution added at end of period
- DRIP off: price return `(r − dividend yield)` compounds, dividend yield paid out as cash (accumulated, no growth)
- Nominal ending balance = ending portfolio + cash dividends
- Real value = nominal ÷ (1 + inflation)^years
- Effective annual rate = `(1 + r/m)^m − 1`

### Default regression

`$5,000 start + $500/month × 20 years @ 8% compounded monthly, DRIP on, inflation 2.5%`
→ **$319,144** ending · $125,000 contributed · $194,144 growth · **$194,764 in today's dollars** · EAR 8.30%
DRIP off (yield 1.5%): $295,453 ending ($31,960 cash dividends) · $180,306 today's dollars.

### Other reference cases

- $0 start + $100/week × 30 yrs @ 7% monthly → $570,421 (contrib $161,000)
- $5,000 + $250 biweekly × 10 yrs @ 10% daily, 3% inflation → $125,054 (real $93,052)
- $0 + $300/month × 25 yrs @ 6% quarterly, DRIP off (2% yield) → $185,968 ($32,025 cash dividends)

Projection only — not financial advice. No fees or taxes included.

## Files

- `index.html` — single-file app (HTML + CSS + JS), SEO meta, JSON-LD, affiliate inset, own product card, FAQ
- `a2hs.js` — shared add-to-home-screen module (byte-identical to `projects/shared/a2hs.js`)
- `icons/` `favicon.svg` `manifest.webmanifest` `previews/og.png` (1200×630)
- `robots.txt` `sitemap.xml` `.nojekyll`
- `tests/verify_app.py` — static + independent Python model + Playwright verification

## Verify

```bash
cd projects/dca-compound-calc && python3 tests/verify_app.py
```
