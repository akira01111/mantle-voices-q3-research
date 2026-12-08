# Claim Assessment

## Evidence classifications

- **PRIMARY-POST-OBSERVATION:** the content and publication metadata of the official Mantle X post were captured.
- **REPORT-CONFIRMED:** the Blockworks Q3 report explicitly states the figure. This does not mean the underlying dataset was independently reconstructed.
- **ARITHMETIC-REPRODUCED:** calculation can be repeated from report values.
- **RPC-CROSS-CHECK:** limited block/network observations matched across two RPC providers.
- **NOT ESTABLISHED:** evidence reviewed does not substantiate the claim.

## Claim register

| Claim | Evidence | Classification | Safe use |
|---|---|---|---|
| Mantle's official post stated listings rose from 400 to 1,473 | Captured official X post, published Dec 4, 2026 | PRIMARY-POST-OBSERVATION | Attribute as Mantle's announcement. |
| Blockworks reports 1,473 listings at Q3-end versus 400 at Q2-end | Blockworks PDF, executive summary and sector analysis | REPORT-CONFIRMED; +268.25% arithmetic reproduced | State that Blockworks reports these listing counts. |
| 1,464 listings were xStocks equities and ETFs | Blockworks PDF, sector analysis | REPORT-CONFIRMED; 99.39% arithmetic reproduced | State category concentration with attribution. |
| Tokenized-stock holder addresses were 3,371, +72.5% QoQ | Blockworks PDF, sector analysis | REPORT-CONFIRMED | State as holder addresses, not unique people or active traders. |
| Tokenized-stock circulating supply value was ~$4.5M, +~17% QoQ | Blockworks PDF, sector analysis | REPORT-CONFIRMED | Attribute to Blockworks; do not confuse it with the $319M all-category tokenized-asset supply. |
| Fluxion tokenized-equity trading was $1.02M versus $1.01M in Q2 | Blockworks PDF, sector analysis | REPORT-CONFIRMED | Describe as broadly steady, matching the report's wording. |
| Listed wrapped-xStocks pairs rose from 12 to 16 | Blockworks PDF, sector analysis | REPORT-CONFIRMED | Pair count establishes more listed pairs, not depth. |
| Stablecoin supply was $552M, versus $500M in Q2 | Blockworks PDF, stablecoin section | REPORT-CONFIRMED; +10.4% arithmetic reproduced | State that the seven-token series excludes USDG. |
| Lending deposits were $338M versus $553M in Q2 and $32M in Q3 2025 | Blockworks PDF, lending section | REPORT-CONFIRMED; -38.9% QoQ and 10.56x YoY arithmetic reproduced | State both directions; 10x YoY does not mean QoQ growth. |
| Total DEX spot volume fell 54.9% QoQ | Blockworks PDF, spot trading section | REPORT-CONFIRMED; arithmetic reproduced | Do not imply tokenized-equity trading fell; Fluxion trading was separately broadly flat. |
| Listing growth proves deeper liquidity | No depth, spreads, slippage, or executable-size evidence in the reviewed material | NOT ESTABLISHED | Do not make this claim. |
| Holder addresses represent unique people or active traders | Address methodology and identity evidence not available | NOT ESTABLISHED | Use the term "holder addresses" only. |
| The $319M, >$350M, and $476M values are the same metric | Report passages do not reconcile definitions, coverage, and dates | NOT ESTABLISHED | Keep them separate or omit from the public argument. |
| Two RPC providers agreed on the Q3-end block hash and historical state test | ZAN and Pocket RPC responses at block 101,341,243 | RPC-CROSS-CHECK | Use only to document the period boundary, not tokenized-asset metrics. |

## Interpretation guardrails
- Listing count measures listed availability, not actual trading, liquidity depth, or beneficial-owner adoption.
- Holder addresses are not people.
- Volume is not depth.
- Aggregate DEX volume, tokenized-asset DEX category volume, and Fluxion tokenized-equity volume are different measures.
- Stablecoin supply does not equal freely available liquidity for tokenized equities.
- Lending deposits can be more than 10x year over year and still be down quarter over quarter.
- Do not describe report-derived figures as independently verified onchain facts.
