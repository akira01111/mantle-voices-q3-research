# Research Brief

## Project
Mantle Voices bounty — Q3 2026.

## Campaign objective
Publish an original, useful X Quote Post quoting a 2026 post from `@Mantle_Official`, then submit the post URL through the campaign form. The selected post is the December 4, 2026 Mantle Q3 update. Keep the post public through the winner announcement.

The campaign rewards clarity, insight, accuracy, and creativity. The work should add an original point of view rather than repeat or praise the announcement. Avoid unsupported price predictions, shilling, and financial advice.

## Selected angle
**From 400 to 1,473: What Does Tokenized Asset Growth Actually Tell Us About Mantle?**

## Primary question
Does the reported increase in tokenized-asset listings demonstrate deeper, more active onchain markets, or does it primarily demonstrate broader asset availability?

## Current evidence-led thesis
Q3 listing growth is substantial and heavily concentrated in xStocks equities and ETFs. However, the report's own activity metrics show tokenized-equity trading broadly flat at about $1.0M quarter over quarter, while circulating stock supply rose about 17%. This supports a distinction between wider availability and increased market activity. It does not, by itself, establish inadequate liquidity or failure: order-book depth, executable size, spreads, and slippage were not established in the evidence collected.

## Report-derived findings
- Tokenized-asset listings increased from 400 at Q2-end to 1,473 at Q3-end (+1,073; approximately +268.3%).
- 1,464 of 1,473 listings were xStocks equities and ETFs (approximately 99.4%).
- Tokenized-stock holder addresses reached 3,371 (+72.5% QoQ); circulating supply value rose approximately 17% to $4.5M.
- Tokenized-equity trading on Fluxion was $1.02M versus $1.01M in Q2, broadly flat.
- The number of listed wrapped-xStocks pairs rose from 12 to 16.
- Tokenized-asset supply was reported at $319M, led by MI4 ($164M), yield-bearing stablecoins ($129M), and tokenized gold ($21M).
- Stablecoin supply was $552M, up from $500M (+10.4%, reported as +10%). The seven-token series excludes USDG.
- Lending deposits ended Q3 at $338M, versus $553M at Q2-end and $32M in Q3 2025. This is down 38.9% QoQ but 10.6x the year-earlier value.
- DEX spot volume was $249M, down 54.9% QoQ. The report attributes much of the fall to an unusually high Q2 contribution from BILL/USDT0. Tokenized assets accounted for $1.3M of DEX volume.

These figures are extracted from the Blockworks Q3 2026 report. They are report-sourced, not independently reproduced onchain measurements.

## Scope
- Q3 2026 figures, with Q2 2026 and Q3 2025 comparisons only where definitions are comparable.
- Tokenized-asset listings and category composition.
- Tokenized-stock holder addresses and circulating supply.
- Tokenized-equity trading activity and listed pairs.
- Stablecoin supply and reported distribution.
- Lending deposits, borrowing, and utilization.
- A bounded historical contract-presence check to understand the limitations of using a current xStocks catalog to reconstruct Q3.

## Required distinctions
Listings are not the same as unique assets, holders, circulating value, or active markets. Holder addresses are not necessarily active traders or beneficial owners. Trading volume is not liquidity depth. Stablecoin supply is not equivalent to liquidity available to trade tokenized equities. Lending deposits, outstanding loans, and utilization are different metrics.

A contract having bytecode at quarter-end proves contract presence at that address and block; it does not prove the asset was listed, had holders, traded, or had meaningful liquidity. A current API catalog is not a historical Q3 listing register.

## Period boundaries
- Q2 2026 end: June 30, 2026.
- Q3 2026 start: July 1, 2026 00:00:00 UTC.
- Q3 2026 end: September 30, 2026.
- Q3 2025 end: September 30, 2025.

The RPC boundary check identified Q3 first block `97,366,844` and Q3 last block `101,341,243`; the first block at or after October 1 was `101,341,244`. The Q3 last-block timestamp was `2026-09-30T23:59:58Z`.

## Editorial constraint
The final piece should be analytical, not promotional. Acknowledge what listing growth establishes while identifying what it does not establish. Keep the central contrast precise: availability expanded sharply; reported tokenized-equity trading was broadly flat. Do not turn the absence of market-depth evidence into a claim that markets were illiquid.

## Status
Source report extracted and key metrics reviewed. Historical RPC boundary and a current-catalog contract-presence screen completed. Asset-level reconciliation of the current catalog to the Q3 listing register remains incomplete. Publication draft remains HELD pending editorial review.
