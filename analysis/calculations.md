# Calculations

## Status
Report-derived arithmetic has been reproduced below. These checks validate calculations from reported values, not the underlying onchain dataset.

| Measure | Calculation | Result |
|---|---|---:|
| Listing increase | 1,473 - 400 | +1,073 listings |
| Listing growth | (1,473 - 400) / 400 × 100 | +268.25% (~268%) |
| xStocks share of listings | 1,464 / 1,473 × 100 | 99.39% |
| Stablecoin supply QoQ | (552 - 500) / 500 × 100 | +10.4% (~10%) |
| Lending deposits QoQ | (338 - 553) / 553 × 100 | -38.88% |
| Lending deposits YoY multiple | 338 / 32 | 10.56x |
| DEX spot volume QoQ | (249 - 552) / 552 × 100 | -54.89% (~-54.9%) |
| Fluxion tokenized-equity trading QoQ | (1.02 - 1.01) / 1.01 × 100 | +0.99% (~flat) |
| Wrapped-xStocks pair-count change | (16 - 12) / 12 × 100 | +33.33% |
| Tokenized-asset share of DEX volume | 1.3 / 249 × 100 | ~0.52% |

Values in millions are used consistently where applicable. Several report inputs are rounded, so derived percentages are approximate.

## Additional arithmetic checks
- Q3 tokenized-asset category counts: 1,464 + 3 + 3 + 2 + 1 = 1,473.
- Stablecoin wallet allocation reported by Blockworks: $446M exchange-labelled (~80.8% of $552M); $55M lending (~10.0%); DEX pools less than $1M (<0.2%). The report rounds the first two to 81% and 10%.
- Bridged components of TVS: $557M canonical + $668M external = $1.225B, approximately 76.1% of $1.61B TVS. The report states approximately 76%.
- Tokenized-asset supply components named in the report: $164M MI4 + $129M yield-bearing stablecoins + $21M tokenized gold = $314M, compared with reported total $319M. The $5M difference is not reconciled in the extracted text; do not assign it to a category.

## RPC boundary arithmetic / identifiers
- Chain ID: 5000 (Mantle Mainnet).
- Q3 first block: 97,366,844 at `2026-07-01T00:00:00Z`.
- Q3 final block: 101,341,243 at `2026-09-30T23:59:58Z`.
- First block at or after October 1: 101,341,244 at `2026-10-01T00:00:00Z`.
- Q3-end block hash: `0x7c8e9a731e84c13701da2c43749a459615d07c6473e8ddca264b6f1caef51343`.

## Current catalog code-presence check (not an asset count)
- Current catalog: 1,513 records.
- Addresses queried: 3,026 (base token + wrapper V2).
- Non-empty bytecode at Q3-end: 2,906 addresses.
- Empty code at Q3-end: 120 addresses.
- These address totals must not be converted into asset totals without grouping each asset's two contract results.
- Binary-search sample UMCx: base token first code block 103,653,592 (`2026-11-23T12:38:16Z`); wrapper V2 first code block 103,653,618 (`2026-11-23T12:39:08Z`).

## Calculation protocol
- Percentage change = ((ending value - beginning value) / beginning value) × 100.
- Year-over-year multiple = current-period value / comparable prior-year value.
- Category share = category count / total count × 100.

Record exact numerator, denominator, units, date, source ID, and exclusions for every calculation. Do not calculate from rounded values if more precise source values are available.

A calculation is valid only if compared values have matching definitions, scope, and measurement basis. Otherwise mark the comparison as not comparable.
