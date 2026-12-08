# Mantle Voices Q3 2026 Research

Evidence-led research on what Mantle's Q3 2026 tokenized-asset listing growth does—and does not—show about onchain market activity.

## Research question

**From 400 to 1,473: what does tokenized-asset listing growth actually tell us about Mantle?**

The research compares the reported expansion in tokenized-asset availability with the report's figures for tokenized-stock holder addresses, circulating supply, tokenized-equity trading, stablecoin distribution, and lending.

## Verified findings in the source report

The following figures are confirmed as statements in the 19-page **Blockworks Advisory Mantle Q3 2026 report**. They are report-sourced figures, not a new independent reconstruction of the underlying datasets.

| Measure | Q3 2026 | Comparison stated in the report |
|---|---:|---|
| Tokenized-asset listings | 1,473 | 400 at Q2-end |
| xStocks equities and ETFs | 1,464 listings | 99.4% of the 1,473 total |
| Tokenized-stock holder addresses | 3,371 | +72.5% QoQ |
| Tokenized-stock circulating supply value | ~$4.5M | ~+17% QoQ |
| Fluxion tokenized-equity trading | $1.02M | $1.01M in Q2; broadly flat |
| Listed wrapped-xStocks pairs | 16 | 12 in Q2 |
| Stablecoin supply | $552M | $500M at Q2-end; seven-token series excludes USDG |
| Lending deposits | $338M | $553M at Q2-end; $32M in Q3 2025 |
| Lending utilization | 43% | 45% in Q2 |
| Total spot DEX volume | $249M | $552M in Q2; -54.9% QoQ |
| Tokenized-asset DEX volume | $1.3M | Report's cross-venue DEX pair-category figure |

Report locations: executive summary (PDF pp. 3–4); tokenized assets and stablecoins (PDF pp. 10–11); spot trading (PDF p. 12); lending (PDF p. 13).

## What the evidence supports

The report supports a clear distinction:

- **Availability expanded sharply:** listings rose from 400 to 1,473, and 1,464 of the Q3 listings were xStocks equities and ETFs.
- **Reported tokenized-equity trading did not rise at the same pace:** Fluxion volume was $1.02M versus $1.01M in Q2, which the report describes as broadly steady.
- **Other measures moved differently:** holder addresses rose 72.5%, while the reported circulating stock supply value rose about 17%.

This supports the interpretation that listing breadth and measured trading activity are different dimensions. It does **not** prove that liquidity was inadequate or that the products failed. The evidence collected here does not establish order-book depth, executable size, spreads, or slippage.

## Reproduced arithmetic

The calculations in `analysis/calculations.md` reproduce arithmetic from rounded values printed in the report:

- Listing growth: +1,073, or +268.25%.
- xStocks share: 1,464 / 1,473 = 99.39%.
- Stablecoin supply change: (552 - 500) / 500 = +10.4%.
- Lending deposits: (338 - 553) / 553 = -38.9% QoQ.
- Lending deposits: 338 / 32 = 10.56x year over year.
- Total DEX spot volume: (249 - 552) / 552 = -54.9% QoQ.

Because several source values are rounded, derived percentages are approximate.

## Evidence standard

This repository distinguishes four evidence types:

1. **Primary-source record** — what the official Mantle post says and when it was published.
2. **Report-confirmed** — what Blockworks explicitly states in its Q3 report. This verifies the report's contents, not the original data collection independently.
3. **Arithmetic reproduced** — calculations that can be recomputed directly from report values.
4. **RPC cross-check** — limited network/block observations returned consistently by two RPC providers. These do not independently verify the report's economic metrics.

Do not upgrade a report-sourced figure into an independently verified onchain fact. Do not present a calculation from rounded inputs as more precise than its source.

## Important exclusions and limitations

- A current xStocks API catalog is not a historical Q3 listing register. It is not used here to assert the Q3 listing total.
- A contract having bytecode at a Q3-end address would prove contract presence only—not listing status, holders, trading, or liquidity. Exploratory current-catalog bytecode-screen counts are excluded from the verified findings in this repository.
- Holder-address methodology has not been independently reconstructed.
- Market-depth measures (depth, executable liquidity, spreads, and slippage) have not been established.
- The report uses several RWA/tokenized-asset totals ($319M, more than $350M, and $476M) in different passages. Their definitions and coverage are not reconciled here; they must not be treated as equivalent.
- The report's $552M stablecoin series covers seven tokens and explicitly excludes USDG.
- Fluxion tokenized-equity trading ($1.02M), tokenized-asset DEX volume ($1.3M), and total DEX spot volume ($249M) are different measures and must not be conflated.

## Repository map

| Path | Purpose |
|---|---|
| `research/` | Research question, scope, and evidence-led brief |
| `sources/` | Primary post and source register |
| `evidence/raw-data/` | Raw source preservation notes and instructions |
| `evidence/screenshots/` | Screenshot provenance instructions |
| `analysis/data-audit.md` | Report-confirmed metrics and limitations |
| `analysis/calculations.md` | Reproducible arithmetic |
| `analysis/claim-assessment.md` | Evidence classification and publication guardrails |
| `publication/draft.md` | Draft placeholder; remains on HOLD |

## Primary sources

- [Mantle official Q3 post — December 4, 2026](https://x.com/Mantle_Official/status/2128806567718027315)
- [Blockworks Advisory — Mantle Token Holder Report Q3 2026 (PDF)](https://blockworks.com/api/investor-report/mantle-token-holder-report-q3-2026/pdf)
- [Blockworks report landing page](https://app.blockworks.com/report/mantle-token-holder-report-q3-2026)

The PDF's recorded SHA-256 and retrieval metadata are in `sources/source-register.md`. The PDF binary and the original HTML capture are not yet tracked in this Git commit; see `evidence/raw-data/README.md`.

## Publication status

**HELD — not ready to publish.** Use only statements traceable to the primary post or the cited report, retain all metric caveats, and do not imply that listing growth alone demonstrates liquidity depth.
