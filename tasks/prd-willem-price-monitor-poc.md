# PRD: Willem Price Monitor PoC

## Introduction

Validate whether Parallel's web intelligence tools can reliably find competitor prices for Dutch white goods (wasmachines, drogers, vaatwassers, koelkasten) given an EAN code. This is a no-code PoC: CLI commands + a Google Sheet. No scripts, no middleware, no automation.

The single question this PoC answers: **"Can Parallel find accurate prices on Dutch appliance webshops?"** If yes, we build the automated pipeline. If not, we stop here.

**Timeline: 1 day.** Test on 3 EANs, tune queries, run full batch, spot-check, decide.

## Goals

- Validate Parallel can extract prices from at least 5 of 7 target Dutch webshops given an EAN
- Establish accuracy rate (extracted price vs actual webshop price)
- Produce a go/no-go recommendation for a full-scale rollout

## Willem's Actual Data

Willem's CSV export has these columns:

| Column | Description | Example |
|--------|-------------|---------|
| `sku` | Willem's internal SKU | 71670 |
| `product_number` | EAN barcode | 4242003916285 |
| `import_name` | Full product name (Dutch) | Siemens WQ35G2DMFG - iQ500 - Warmtepompdroger... |
| `Adviesprijs ex BTW` | Wholesale cost ex-VAT | € 626,00 |
| `adviesprijs` | Manufacturer MSRP incl BTW | € 757,46 |
| `product_internet_prijs` | Willem's selling price | € 749,00 |

Key observations:
- All 20 sample products are white goods (Bosch, Siemens, AEG, Miele, Samsung, Hisense, ETNA)
- Prices use Dutch formatting: `€ 626,00` (comma = decimal separator)
- `adviesprijs` (MSRP) is already in the data — no scraping needed to compare Willem vs retail price
- Some products share similar names but have different EANs (e.g., SKU 72588 and 75242 are both "Bosch WAN28270NL" variants)

## Target Webshops

| Webshop | Domain | Tier | Expectation |
|---------|--------|------|-------------|
| Tweakers Pricewatch | tweakers.net | 1 — aggregator | High confidence. Structured price comparison, indexes EANs. Covers most Dutch shops in one source. |
| Bol.com | bol.com | 1 — major | High confidence. Largest NL marketplace. |
| Coolblue | coolblue.nl | 1 — major | High confidence. Major appliance retailer. |
| MediaMarkt | mediamarkt.nl | 1 — major | Medium-high confidence. Large chain. |
| Bemmel & Kroon | bemmelenkroon.nl | 2 — regional | Unknown. Small regional shop. May not be indexed by Parallel. |
| Hanze Witgoed | hanzewitgoed.nl | 2 — regional | Unknown. Small regional shop. |
| Flevo Witgoed | flevowitgoed.nl | 2 — regional | Unknown. Small regional shop. |

## PoC Steps

### Step 1: Test Enrich on 3 EANs

Before running the full batch, test with 3 EANs from different brands to validate query quality and tune enriched-column descriptions.

Pick 3 EANs with known prices (manually check the webshops first so you have ground truth):
- 1 popular brand (e.g., Bosch WAN28270NL — SKU 72588, EAN 4242005418190)
- 1 premium brand (e.g., Miele TSA 523 WP — SKU 74404, EAN 4002516865841)
- 1 budget brand (e.g., Hisense DH3S802BW2 — SKU 72047, EAN 6901101829634)

Create a 3-row test CSV and run:

```bash
parallel-cli enrich run \
  --source-type csv \
  --source test_3_eans.csv \
  --target test_results.csv \
  --processor pro \
  --source-columns '[
    {"name": "sku", "description": "Willem internal SKU code"},
    {"name": "product_number", "description": "EAN/barcode of the product"},
    {"name": "import_name", "description": "Full product name in Dutch"},
    {"name": "product_internet_prijs", "description": "Willem current selling price in EUR"}
  ]' \
  --enriched-columns '[
    {"name": "prijs_tweakers", "description": "Lowest price listed on tweakers.net/pricewatch for this EAN, in EUR"},
    {"name": "prijs_bolcom", "description": "Current selling price on bol.com for this EAN, in EUR"},
    {"name": "prijs_coolblue", "description": "Current selling price on coolblue.nl for this EAN, in EUR"},
    {"name": "prijs_mediamarkt", "description": "Current selling price on mediamarkt.nl for this EAN, in EUR"},
    {"name": "prijs_bemmel_kroon", "description": "Current selling price on bemmelenkroon.nl for this EAN, in EUR"},
    {"name": "prijs_hanze_witgoed", "description": "Current selling price on hanzewitgoed.nl for this EAN, in EUR"},
    {"name": "prijs_flevo_witgoed", "description": "Current selling price on flevowitgoed.nl for this EAN, in EUR"}
  ]'
```

**Check results against ground truth.** If accuracy is low:
- Tweak enriched-column descriptions (e.g., more specific instructions, include product name)
- Re-run until at least the tier-1 shops return correct prices
- Only proceed to Step 2 when the query produces accurate results for tier-1 shops

### Step 2: Full Enrich on All 20 EANs

Once query descriptions are tuned, run the full batch:

```bash
parallel-cli enrich run \
  --source-type csv \
  --source willems_skus.csv \
  --target baseline_prices.csv \
  --processor pro \
  --source-columns '[
    {"name": "sku", "description": "Willem internal SKU code"},
    {"name": "product_number", "description": "EAN/barcode of the product"},
    {"name": "import_name", "description": "Full product name in Dutch"},
    {"name": "product_internet_prijs", "description": "Willem current selling price in EUR"}
  ]' \
  --enriched-columns '[
    {"name": "prijs_tweakers", "description": "Lowest price listed on tweakers.net/pricewatch for this EAN, in EUR"},
    {"name": "prijs_bolcom", "description": "Current selling price on bol.com for this EAN, in EUR"},
    {"name": "prijs_coolblue", "description": "Current selling price on coolblue.nl for this EAN, in EUR"},
    {"name": "prijs_mediamarkt", "description": "Current selling price on mediamarkt.nl for this EAN, in EUR"},
    {"name": "prijs_bemmel_kroon", "description": "Current selling price on bemmelenkroon.nl for this EAN, in EUR"},
    {"name": "prijs_hanze_witgoed", "description": "Current selling price on hanzewitgoed.nl for this EAN, in EUR"},
    {"name": "prijs_flevo_witgoed", "description": "Current selling price on flevowitgoed.nl for this EAN, in EUR"}
  ]'
```

**Output:** CSV with 20 rows × 7 new price columns. Empty cells where not found.

### Step 3: Manual Accuracy Check

Open `baseline_prices.csv` in Google Sheets. For each webshop:
- Pick 3 EANs where a price was returned
- Manually visit the webshop and verify the price matches
- Record in the sheet: `correct` / `wrong` / `not_found`

Fill in the coverage + accuracy matrix:

```
                    Tweakers  Bol.com  Coolblue  MediaMarkt  B&K  Hanze  Flevo
Prices found (/20)     ?         ?        ?          ?        ?     ?      ?
Spot-check correct     ?/3       ?/3      ?/3        ?/3      ?/3   ?/3    ?/3
```

**Go/no-go gate:** If fewer than 4 webshops return prices for >50% of EANs, proceed to diagnostics (see below) before declaring no-go.

### Step 4: Write Up Findings

Produce a simple findings doc:
- Coverage: X of 7 shops work reliably
- Accuracy: X% of extracted prices were correct
- Recommendation: go / no-go for full pipeline build
- Known gaps: which shops don't work and why

## Diagnostic Checklist (if enrich accuracy is low)

If the enrich results are poor (<70% accuracy or <4 shops returning data), run these diagnostics before declaring no-go:

1. **Check if Parallel can find the products at all:**
   ```bash
   parallel-cli search "EAN 4242005418190 Bosch WAN28270NL prijs" \
     --include-domains bol.com,coolblue.nl,mediamarkt.nl,tweakers.net
   ```
   If search finds the product pages, the issue is query tuning, not data availability.

2. **Extract price from a known product page:**
   ```bash
   parallel-cli extract <product_url_from_search> \
     --objective "Find the current selling price in EUR"
   ```
   If extract returns the correct price, enrich can be tuned to do the same.

3. **Try Tweakers Pricewatch as a single source:**
   ```bash
   parallel-cli search "site:tweakers.net/pricewatch EAN 4242005418190" --max-results 3
   ```
   Tweakers aggregates all Dutch shop prices — if individual shops fail, Tweakers may be sufficient.

4. **Conclusion:**
   - If search + extract work but enrich doesn't → query tuning issue (fixable)
   - If search can't find products → data availability issue (may be a blocker)
   - If only Tweakers works → viable with Tweakers as sole source, but limited to shops they index

## Scenario Classification (manual, in the spreadsheet)

During the PoC, these scenarios are checked manually in Google Sheets using formulas:

| Scenario | Spreadsheet logic | Status |
|----------|-------------------|--------|
| Competitor cheaper than Willem | `competitor_price < product_internet_prijs` | ACTIE VEREIST |
| Competitor dropped price but Willem still cheapest | `competitor_price dropped` AND `product_internet_prijs < all competitors` | OK (informatief) |
| Willem below MSRP | `product_internet_prijs < adviesprijs` | OK (ruimte) — already computable from the CSV, no scraping needed |

Note: Scenario 3 ("Willem below retail price") is answerable from Willem's own data. The `adviesprijs` column IS the manufacturer's recommended retail price. A simple formula `=product_internet_prijs < adviesprijs` flags these — e.g., SKU 72675 sells at €619 vs MSRP of €648,56.

## Success Criteria

- **Coverage**: ≥5 of 7 webshops return prices for ≥50% of the 20 EANs
- **Accuracy**: ≥90% of spot-checked prices match the actual webshop price
- **Go/no-go**: Clear recommendation with documented coverage gaps

## Non-Goals

- No monitoring / change detection (Phase 2 if go)
- No Python scripts or middleware code
- No automated Excel output or formatting
- No webhook receiver
- No EAN→SKU mapping logic (manual in spreadsheet)
- No automated scenario classification
- No historical price tracking or trend analysis
- No scaling to full catalog
- No email/Slack/Teams notifications
- No automated repricing

## Known Risks

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Small regional shops (B&K, Hanze, Flevo) not indexed by Parallel | High | Accept gaps. Tweakers Pricewatch may aggregate their prices anyway. |
| EAN not exposed on webshop product pages | Medium | Parallel may fall back to product name matching. Verify in spot-check. |
| Enrich query descriptions don't produce accurate results | Medium | Step 1 tests on 3 EANs first. Diagnostic checklist if accuracy is low. |
| Dutch price format (€1.199,00) parsed incorrectly by Parallel | Low | Spot-check catches this. Parallel likely handles locale-aware parsing. |

## Open Questions

1. How many active SKUs/EANs does Willem have in total? (impacts whether to scale with monitors or periodic batch enrich + diff)
2. Should we track price increases as well as decreases?
