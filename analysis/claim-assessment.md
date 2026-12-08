# Claim Assessment

## Overall status
**REPORT-SOURCED FIGURES REVIEWED; INDEPENDENT VALIDATION IS PARTIAL.**

The Blockworks PDF is the underlying source for the detailed Q3 figures below. Extracting the PDF establishes what Blockworks reported; it does not independently validate the original data collection or methodology.

| Claim | Origin | Evidence / assessment | Current classification |
|---|---|---|---|
| Tokenized-asset listings increased from 400 to 1,473 | Mantle official post; Blockworks report | Report gives Q2-end 400, Q3-end 1,473, and category split summing to 1,473. | REPORT-SOURCED; arithmetic checked |
| 1,464 of 1,473 listings were xStocks equities and ETFs | Blockworks report | Category breakdown; 99.39% calculated. | REPORT-SOURCED; arithmetic checked |
| Tokenized-stock holders rose 73% | Mantle official post | Blockworks reports 3,371 holder addresses and +72.5% QoQ. Exact holder inclusion and snapshot methodology not independently reconstructed. | REPORT-SOURCED; method open |
| Tokenized-stock circulating supply rose about 17% to $4.5M | Blockworks report | Reported in Sector Analysis. | REPORT-SOURCED |
| Tokenized-equity trading remained broadly steady | Blockworks report | Fluxion: $1.02M Q3 versus $1.01M Q2, across 16 versus 12 listed wrapped-xStocks pairs. | REPORT-SOURCED; arithmetic checked |
| Listing growth proves deeper liquidity | Possible interpretation | Listings and volume do not establish executable depth, spreads, or slippage. | NOT ESTABLISHED |
| Stablecoin supply rose 10% to $552M | Mantle official post; Blockworks report | Report gives $552M versus $500M; calculated +10.4%. Seven-token series excludes USDG. | REPORT-SOURCED; arithmetic checked; scope caveat |
| Lending deposits were 10x YoY | Mantle official post; Blockworks report | $338M Q3 2026 versus $32M Q3 2025 = 10.56x. But Q3 deposits were down 38.9% QoQ from $553M. | REPORT-SOURCED; arithmetic checked; direction caveat |
| DEX spot volume fell 55% QoQ | Blockworks report | $249M versus $552M = -54.89%; report attributes much of fall to BILL/USDT0 comparison base. Tokenized-equity trading was separately broadly flat. | REPORT-SOURCED; arithmetic checked |
| Current xStocks catalog equals Q3 listings | Current xStocks API | December 8 catalog has 1,513 records; this is not a historical Q3 listing register. | REJECTED AS A HISTORICAL PROXY |
| Current catalog contract addresses existed at Q3-end | xStocks API + Mantle RPC | ZAN checked 3,026 addresses at Q3-end: 2,906 had code, 120 had no code. Address-level only; full result set not cross-checked provider-by-provider. | RPC OBSERVATION; not proof of historical listing |
| UMCx current catalog addresses were deployed during Q3 | xStocks API + Mantle RPC | Both current UMCx addresses had no code at Q3-end; ZAN first-code blocks were Nov 23, 2026. Base-token code/block matched with Pocket and ZAN; wrapper confirmed by ZAN and later matched by Pocket. | SAMPLE RPC OBSERVATION; not representative of whole catalog |
| $319M, >$350M, $476M, 1,340, and 1,473 describe the same metric | Blockworks report | They appear in different report passages; definitions, date bases, and scope are not reconciled in extracted text. | UNKNOWN / RECONCILIATION OPEN |

## Interpretation guardrails
- A larger listing count can establish wider listed-asset availability when the count is properly defined and reported.
- Listing count alone cannot establish liquidity depth, market quality, or meaningful adoption.
- Holder-address growth alone cannot establish unique people, active traders, or beneficial owners.
- Aggregate DEX volume and tokenized-equity volume must not be conflated.
- Stablecoin supply does not equal freely available liquidity for tokenized equities; the report says most supply was in exchange-labelled wallets.
- Lending deposits can be more than 10x year over year while remaining down quarter over quarter. State both comparisons.
- Bytecode presence proves only code at an address and block. It does not prove listing status, holder count, asset supply, trading, or liquidity.
- Conflicting totals must be traced to definitions, dates, and coverage before any reconciliation.
