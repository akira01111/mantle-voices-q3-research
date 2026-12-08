# Data Audit

## Status
**PRIMARY-SOURCE EXTRACTION COMPLETE. REPORT FIGURES AND THEIR ARITHMETIC HAVE BEEN REVIEWED. UNDERLYING METRICS ARE NOT ALL INDEPENDENTLY RECONSTRUCTED.**

The 19-page Blockworks Q3 2026 PDF was downloaded and text-extracted. Entries below state what the report says. This is not a claim that Blockworks' underlying raw datasets have been independently re-collected.

## Report-confirmed figures

| Metric | Q3 2026 value | Comparison / scope | Report location |
|---|---:|---|---|
| Tokenized-asset listings | 1,473 | 400 at Q2-end | PDF pp. 3, 10 |
| Equities and ETFs | 1,464 listings | 1,464 / 1,473 = 99.4% | PDF p. 10 |
| Other listing categories | 3 Treasury products; 3 commodities; 2 yield-bearing stablecoins; 1 MI4 | Categories sum to 1,473 | PDF p. 10 |
| Tokenized-stock holder addresses | 3,371 | +72.5% QoQ | PDF p. 10 |
| Tokenized-stock circulating supply value | ~$4.5M | +~17% QoQ | PDF pp. 10–11 |
| Fluxion tokenized-equity trading | $1.02M | $1.01M in Q2; described as broadly steady | PDF p. 11 |
| Listed wrapped-xStocks pairs | 16 | 12 in Q2 | PDF p. 11 |
| Tokenized-asset supply | $319M | MI4 $164M; yield-bearing stablecoins $129M; tokenized gold $21M | PDF p. 7 and p. 10 |
| Stablecoin supply | $552M | $500M Q2-end; seven-token series excludes USDG | PDF p. 11 |
| Stablecoin distribution | $446M exchange-labelled wallets; $55M lending; < $1M DEX pools | Report states 81%, 10%, and <1% respectively | PDF p. 11 |
| Stablecoin transfer activity | $4.7B across 1.24M transfers | Reported velocity ~9 | PDF p. 11 |
| Lending deposits | $338M | $553M Q2-end; $32M Q3 2025 | PDF p. 13 |
| Outstanding lending borrows | $146M | Q3-end | PDF p. 13 |
| Lending utilization | 43% | 45% in Q2 | PDF pp. 3, 13 |
| Total spot DEX volume | $249M | $552M Q2; -54.9% QoQ | PDF p. 12 |
| Tokenized-asset DEX pair-category volume | $1.3M | Across venues; distinct from Fluxion tokenized-equity volume | PDF p. 12 |

## Verified arithmetic from report values

See `analysis/calculations.md` for formulas. The reproduced results are:
- Listings: +1,073, or +268.25%.
- xStocks equities/ETFs share: 99.39%.
- Stablecoin supply: +10.4% QoQ from $500M to $552M.
- Lending deposits: -38.9% QoQ from $553M to $338M.
- Lending deposits: 10.56x YoY from $32M to $338M.
- Total DEX volume: -54.9% QoQ from $552M to $249M.

These calculations reproduce arithmetic only; rounded report inputs limit precision.

## Confirmed distinctions and cautions

### Listings and activity
The listing total is not a measure of holder count, circulating value, trading activity, or liquidity depth. The report's Fluxion tokenized-equity volume was $1.02M versus $1.01M in Q2, while listed pairs rose from 12 to 16.

### Three different trading measures
- $1.02M: Fluxion tokenized-equity trading.
- $1.3M: tokenized assets as a DEX pair category across venues.
- $249M: total spot DEX volume.

These are not interchangeable. The aggregate DEX-volume decline must not be described as a decline in tokenized-equity trading.

### Stablecoins
The $552M figure is a seven-token series and explicitly excludes USDG. The report states $446M was in exchange-labelled wallets, $55M in lending markets, and less than $1M in DEX pools. Do not describe the full $552M as immediately available liquidity for tokenized equities.

### Lending
The 10x YoY comparison and the QoQ decline can both be true: deposits were $338M versus $32M in Q3 2025, but $338M versus $553M at Q2-end.

### Unreconciled report aggregates
The report also mentions tokenized-asset supply of $319M, tokenized RWA value above $350M, and distributed asset value of $476M alongside 1,340 assets. The extracted report text does not reconcile their definitions, dates, or scope. Do not treat these values as the same metric.

## RPC infrastructure cross-check

Two Mantle RPC endpoints returned the same chain ID (5000), Q3-end block hash, and historical `eth_getBalance` response at block `101341243`. The Q3 block boundaries and hash are documented in `sources/source-register.md`.

This is a limited infrastructure check. It is not an independent validation of the report's tokenized-asset, holder, volume, stablecoin, or lending datasets.

## Excluded from verified findings

A December 8 current xStocks API catalog and a one-provider code-presence scan of addresses in that catalog were exploratory checks only. A current catalog is not a Q3 snapshot, and code presence does not prove Q3 listing or market activity. Their counts are intentionally excluded from the verified findings and from the article thesis.
