# Data Audit

## Audit status
**REPORT EXTRACTION COMPLETE; METRIC INTERPRETATION PARTIALLY COMPLETE; INDEPENDENT HISTORICAL RECONSTRUCTION INCOMPLETE.**

The 19-page Blockworks Q3 2026 PDF was downloaded and text-extracted. The figures below are transcribed from that report unless explicitly marked as a calculation or RPC observation. PDF extraction verifies what the report says; it does not independently verify the underlying data.

## Report metrics

| Metric | Q3 2026 report figure | Comparison / definition | Audit status |
|---|---:|---|---|
| Tokenized-asset listings | 1,473 | 400 at Q2-end; +1,073 / +268.3% calculated | REPORT-SOURCED |
| Listing categories | 1,464 equities/ETFs; 3 Treasuries; 3 commodities; 2 yield-bearing stablecoins; 1 MI4 | Categories sum to 1,473 | REPORT-SOURCED; arithmetic reconciles |
| Tokenized-stock holder addresses | 3,371 | +72.5% QoQ (official post rounds to +73%) | REPORT-SOURCED; address methodology not independently reconstructed |
| Tokenized-stock circulating supply value | ~$4.5M | +~17% QoQ | REPORT-SOURCED |
| Tokenized-equity trading | $1.02M | Fluxion; $1.01M in Q2; broadly flat | REPORT-SOURCED |
| Wrapped-xStocks pairs | 16 | 12 in Q2 | REPORT-SOURCED; pair count does not prove depth |
| Tokenized-asset supply | $319M | MI4 $164M; yield-bearing stablecoins $129M; tokenized gold $21M | REPORT-SOURCED; listed components total $314M, residual/rounding not explained in extracted text |
| Stablecoin supply | $552M | $500M Q2-end; seven-token series; USDG excluded | REPORT-SOURCED |
| Stablecoin distribution | $446M exchange-labelled wallets; $55M lending markets; < $1M DEX pools | Report describes these as 81%, 10%, and less than 1% respectively | REPORT-SOURCED |
| Stablecoin transfers | $4.7B across 1.24M transfers | Reported velocity approximately 9 | REPORT-SOURCED |
| Lending deposits | $338M | $553M Q2-end; $32M Q3 2025 | REPORT-SOURCED |
| Outstanding lending borrows | $146M | Q3-end | REPORT-SOURCED |
| Lending utilization | 43% | 45% in Q2 | REPORT-SOURCED |
| DEX spot volume | $249M | $552M in Q2; -54.9% QoQ | REPORT-SOURCED |
| Tokenized assets in DEX volume | $1.3M | Across venues; different metric from Fluxion tokenized-equity trading | REPORT-SOURCED |
| Daily active addresses | 1,681 | +6% QoQ | REPORT-SOURCED |
| Median transaction fee | $0.0027 | -45% QoQ | REPORT-SOURCED |
| Sequencer gross margin | 96.9% | Q2: 97.8% | REPORT-SOURCED |
| Treasury | $2.42B | +59% QoQ; mainly MNT valuation effect | REPORT-SOURCED |

## Material definition and reconciliation issues

### 1. Listings versus asset-market activity
The report's Q3 total is a listing count. Equities and ETFs account for 1,464 of 1,473 listings. The count does not establish active trading, holder distribution, market depth, or unique beneficial investors.

### 2. Stablecoin series and USDG
The $552M stablecoin supply series covers seven tokens and explicitly excludes USDG. Do not describe $552M as including USDG. The report separately says native USDG issuance began September 3, 2026.

### 3. Tokenized-asset totals differ
The report contains several values that are not reconciled in the extracted text:
- $319M tokenized-asset supply in the TVS/sector analysis;
- tokenized RWA value above $350M (+73% YTD) in management commentary;
- $476M distributed asset value and 1,340 tokenized assets in management commentary;
- 1,473 tokenized-asset listings in the executive summary and sector analysis.

These may have different definitions, coverage, or dates. Do not combine or reconcile them without a clear source definition.

### 4. Trading-volume measures are not interchangeable
- $1.02M is tokenized-equity trading on Fluxion.
- $1.3M is tokenized-asset trading volume as a DEX pair category across venues.
- $249M is total spot DEX volume.

Do not use the 55% decline in total DEX volume as proof that tokenized-equity activity declined. The report says Fluxion tokenized-equity trading was broadly steady.

### 5. Lending's QoQ and YoY direction differs
Deposits rose to $338M from the July 30 low of $236M, but remained below the $553M Q2-end value. The 10x YoY statement is supported by $338M versus $32M in Q3 2025; it does not imply QoQ growth.

## Historical contract-presence screen

A Q3-end RPC boundary was established on Mantle Mainnet (chain ID 5000):
- First Q3 block: `97,366,844`.
- Last Q3 block: `101,341,243` (`2026-09-30T23:59:58Z`).
- First Q4 block: `101,341,244`.

The full current xStocks Mantle API catalog contained 1,513 records on December 8, 2026. The audit queried `eth_getCode` for 3,026 current contract addresses (base token and wrapper V2 per record) at block `101,341,243` using ZAN:
- 2,906 addresses returned non-empty bytecode.
- 120 addresses returned `0x` (no code at that address and block).

**Interpretation boundary:** this screens current catalog addresses for code presence at Q3-end. It does not establish which assets were listed in Q3, and the 120 missing-code addresses are not automatically 60 assets. Asset-level aggregation and historical listing records are still required. Provider cross-checking of the full 3,026-address result set was not performed.

UMCx illustrates the time mismatch: the current API addresses for its base token and wrapper were not deployed at the Q3-end block. ZAN identified first code blocks on November 23, 2026; see `sources/source-register.md`.

## Remaining audit gaps
1. Reconstruct the asset-level status of the 120 no-code addresses without assuming pairs.
2. Obtain a historical xStocks/Mantle listing register or dated listing events to establish Q3 membership.
3. Confirm holder-address methodology and, if feasible, reproduce Q2/Q3 holder snapshots.
4. Establish whether depth, spread, slippage, or executable-liquidity data exists; otherwise retain as UNKNOWN.
5. Trace definitions and dates behind $319M, >$350M, $476M, 1,340, and 1,473.
6. Keep the report's own figures distinct from independently reproduced onchain facts.
