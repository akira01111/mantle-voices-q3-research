# Research Questions

| # | Question | Current status |
|---|---|---|
| 1 | What exactly does the reported increase from 400 to 1,473 represent: listings, distinct assets, trading pairs, or another unit? | **PARTIALLY ANSWERED** — Blockworks labels these as tokenized-asset listings; Q3 category breakdown is available. Do not equate listings with trading pairs or market depth. |
| 2 | What asset categories make up the Q3 2026 listing total, and how concentrated is the total in any one category or issuer? | **ANSWERED FROM REPORT** — 1,464 equities/ETFs, 3 tokenized Treasury products, 3 commodities, 2 yield-bearing stablecoins, and 1 MI4 token. 99.4% are xStocks equities/ETFs. |
| 3 | How are tokenized-stock holder addresses defined and counted? Are Q2 and Q3 figures based on comparable snapshots and eligibility rules? | **PARTIALLY ANSWERED** — report states 3,371 holder addresses and +72.5% QoQ. Underlying address methodology and independent snapshot reconstruction remain open. |
| 4 | What do circulating supply and market value indicate about the scale of tokenized-stock deployment? | **ANSWERED FROM REPORT, NOT INDEPENDENTLY RECONSTRUCTED** — circulating supply value approximately $4.5M, +17% QoQ. |
| 5 | What trading volume was recorded for tokenized equities in Q3, on which venues, and over what exact period? | **ANSWERED FROM REPORT** — Fluxion tokenized-equity trading $1.02M across 16 listed wrapped-xStocks pairs; Q2 was $1.01M across 12 pairs. |
| 6 | Is there evidence of market depth, such as order-book depth, executable liquidity, spreads, or slippage? If not, do not claim that volume establishes depth. | **OPEN** — report figures reviewed do not establish those depth measures. |
| 7 | How do stablecoin supply and distribution relate to actual tokenized-asset trading or lending use? | **PARTIALLY ANSWERED** — $552M supply; $446M exchange-labelled wallets, $55M lending markets, less than $1M DEX pools. USDG excluded from the seven-token supply series. Direct causal linkage to equity liquidity is not established. |
| 8 | How do lending deposits, outstanding borrowing, and utilization compare across Q2 2026, Q3 2026, and Q3 2025? | **ANSWERED FROM REPORT** — Q3 deposits $338M vs $553M Q2 and $32M Q3 2025; Q3 utilization 43% vs 45% Q2. |
| 9 | Do apparently different RWA or tokenized-asset totals refer to different definitions, coverage, or dates? | **OPEN / DISCREPANCY LOGGED** — report cites $319M tokenized-asset supply, >$350M tokenized RWA value (+73% YTD), and $476M distributed asset value alongside 1,340 assets. Definitions and coverage are not reconciled in the extracted text. |
| 10 | Which conclusions are directly supported, which are reasonable inferences, and which remain unknown? | **PARTIALLY ANSWERED** — see `analysis/claim-assessment.md`. |

## Additional historical reconstruction question
Can the current xStocks Mantle catalog be treated as the Q3 listing set? **No.** The catalog was retrieved on December 8, 2026 and is a current snapshot. A historical `eth_getCode` screen can test whether those current addresses existed at Q3-end, but bytecode presence is not proof of Q3 listing and the current catalog is not a historical registry.
