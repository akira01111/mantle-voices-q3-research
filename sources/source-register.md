# Source Register

| ID | Source | Type | Relevant date / scope | Intended use | Status and limitation |
|---|---|---|---|---|---|
| S-001 | https://x.com/Mantle_Official/status/2128806567718027315 | Official Mantle X post | Published Dec 4, 2026; Q3 2026 claims | Identify the public claims and selected Quote Post | HTML capture succeeded on Dec 8, 2026 (HTTP 200). Post states 400→1,473 listings, +73% stock holders, stablecoins +10% to $552M, and lending deposits 10x YoY. The post is the claim source, not independent corroboration. |
| S-002 | https://blockworks.com/api/investor-report/mantle-token-holder-report-q3-2026/pdf | Blockworks Advisory Q3 2026 report, PDF | Q3 2026; report contains 19 PDF pages | Metric definitions, category breakdowns, tables, and quarter comparisons | Download succeeded on Dec 8, 2026; HTTP 200; PDF 1.7; 6,117,054 bytes; SHA-256 `78fa9ae04e1e8d7e62224a3e7b843b39f4a99321f9f169ee3d21636e6f73e6f4`. Text extracted with `pypdf` to `/tmp/mantle-q3-2026-report-extracted.txt`. Report-derived figures are not independently reproduced merely by extraction. |
| S-003 | https://app.blockworks.com/report/mantle-token-holder-report-q3-2026 | Blockworks report landing page | Retrieved Dec 8, 2026 | Landing-page access record | Direct page returned HTTP 429 / Vercel Security Checkpoint. This response is not report content. The PDF endpoint in S-002 was used instead. |
| S-004 | https://api.xstocks.fi/api/v2/public/assets?network=Mantle&page=0 | xStocks public Assets API | Current snapshot retrieved Dec 8, 2026; chain ID 5000 / Mantle | Current catalog and current contract-address inventory | All 16 pages retrieved: 1,513 catalog records. Full local JSON snapshot: `/tmp/mantle_xstocks_current_api_snapshot.json`; SHA-256 `99d33ae03910960833ad56641dc69c9aa47c5ba22419e118e4d1ba573d47b2fc`. This is a December current-state catalog, not a Q3 historical listing register. |
| S-005 | `https://mantle.api.pocket.network` and `https://api.zan.top/mantle-mainnet` | Mantle JSON-RPC providers | Historical block and state checks | Establish Q3 block boundary and perform historical code-presence checks | Both providers returned chain ID 5000, the same Q3-end block hash, and the same historical `eth_getBalance` result at block `101341243`. Full 3,026-address `eth_getCode` screen was completed on ZAN and checkpointed locally. Provider agreement on every code result was not performed. |

## S-005 block boundary record
- Q3 first block: `97,366,844`, timestamp `2026-07-01T00:00:00Z`.
- Q3 final block: `101,341,243`, timestamp `2026-09-30T23:59:58Z`.
- First block at or after Q4: `101,341,244`, timestamp `2026-10-01T00:00:00Z`.
- Q3-end block hash: `0x7c8e9a731e84c13701da2c43749a459615d07c6473e8ddca264b6f1caef51343`.

## S-005 current-catalog code-presence screen
- Current API catalog records: 1,513.
- Contract addresses screened: 3,026 (one base-token address and one wrapper V2 address per catalog record).
- At Q3-end, ZAN returned `CODE_PRESENT_AT_Q3` for 2,906 addresses and `NO_CODE_AT_Q3` for 120 addresses.
- The local checkpoint is `/tmp/mantle_xstocks_q3_bytecode_checkpoint.json`; no checkpoint checksum was recorded in the supplied output.
- These are **address-level** results. Do not divide the 120 missing-code addresses by two or present them as 60 assets without an asset-level aggregation. Do not treat `CODE_PRESENT_AT_Q3` as proof of listing, holders, trades, or liquidity.
- UMCx sample: current API addresses for base token and wrapper V2 had no code at Q3-end. ZAN binary search identified first code blocks `103,653,592` (`2026-11-23T12:38:16Z`) and `103,653,618` (`2026-11-23T12:39:08Z`) respectively. Base-token block and bytecode were matched by Pocket and ZAN. Wrapper was confirmed by ZAN; Pocket's later check returned a matching result at the candidate block.

## Source handling rules
For every additional source, record publisher/author, exact URL, publication date and relevant snapshot date, metric definition and units, relevant page/table/chart, retrieval date, source type, and limitations or conflicts.

Do not treat a source's repetition of another publisher's figure as independent corroboration. Keep current API data separate from Q3 historical evidence. Raw files generated in `/tmp` are local temporary artifacts and have not yet been added to the Git repository.
