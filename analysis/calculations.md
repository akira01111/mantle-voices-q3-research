# Calculations

## Status
The following arithmetic has been reproduced from values printed in the Blockworks Q3 2026 report. It does not independently verify the source dataset.

| Measure | Calculation | Result |
|---|---|---:|
| Listing increase | 1,473 - 400 | +1,073 listings |
| Listing growth | (1,473 - 400) / 400 × 100 | +268.25% |
| xStocks share of listings | 1,464 / 1,473 × 100 | 99.39% |
| Stablecoin supply QoQ | (552 - 500) / 500 × 100 | +10.4% |
| Lending deposits QoQ | (338 - 553) / 553 × 100 | -38.88% |
| Lending deposits YoY multiple | 338 / 32 | 10.56x |
| DEX spot volume QoQ | (249 - 552) / 552 × 100 | -54.89% |
| Wrapped-xStocks pair-count change | (16 - 12) / 12 × 100 | +33.33% |
| Tokenized-asset share of DEX volume | 1.3 / 249 × 100 | ~0.52% |

The report's $1.02M and $1.01M Fluxion volume values are rounded. The correct description is **broadly flat**, as the report states; the apparent 0.99% difference should not be presented as a precise growth rate.

## Category count check
1,464 equities/ETFs + 3 Treasury products + 3 commodities + 2 yield-bearing stablecoins + 1 MI4 token = 1,473 listings.

## Stablecoin allocation arithmetic
- $446M / $552M = 80.8% (report rounds to 81%).
- $55M / $552M = 10.0% (report states 10%).
- DEX pools held less than $1M, or less than 0.2% of $552M.

## Total Value Secured composition check
- Canonically bridged: $557M.
- Externally bridged: $668M.
- Natively minted: $70M.
- Tokenized-asset supply: $319M.
- Sum of rounded components: $1.614B, consistent with the report's rounded $1.61B total.
- Bridged components: $557M + $668M = $1.225B, approximately 76.1% of $1.61B.

## Reproducibility note
All amounts are in USD unless stated otherwise. Values are in millions where shown as `M` in the source. Derived percentages are approximate because Blockworks rounds several inputs. The source PDF is S-002 in `sources/source-register.md`.
