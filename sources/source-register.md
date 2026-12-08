# Source Register

| ID | Source | Type | Relevant date / scope | Evidence retained | Limitation |
|---|---|---|---|---|---|
| S-001 | https://x.com/Mantle_Official/status/2128806567718027315 | Official Mantle X post | Published Dec 4, 2026; statements about Q3 2026 | HTML retrieval returned HTTP 200 on Dec 8, 2026. X page metadata records publication at `2026-12-04T11:00:11Z`. | Confirms the post's content and timestamp, not the underlying Q3 metrics. |
| S-002 | https://blockworks.com/api/investor-report/mantle-token-holder-report-q3-2026/pdf | Blockworks Advisory Q3 2026 report, PDF | Q3 2026; 19 PDF pages | Download returned HTTP 200 on Dec 8, 2026. PDF 1.7; 6,117,054 bytes; SHA-256 `78fa9ae04e1e8d7e62224a3e7b843b39f4a99321f9f169ee3d21636e6f73e6f4`. Text extracted with `pypdf`. | Confirms what Blockworks reports. The underlying datasets and all metric methodologies were not independently reconstructed. |
| S-003 | https://mantle.api.pocket.network and https://api.zan.top/mantle-mainnet | Mantle JSON-RPC providers | Mantle Mainnet, Q3 2026 block boundary | Both returned chain ID 5000, the same Q3-end block hash, and the same historical `eth_getBalance` response at block `101341243`. | Limited infrastructure cross-check only; does not independently verify the report's economic metrics. |

## Block boundary observation (S-003)
- Chain ID: `5000` (Mantle Mainnet).
- First Q3 block identified: `97,366,844`, timestamp `2026-07-01T00:00:00Z`.
- Last Q3 block identified: `101,341,243`, timestamp `2026-09-30T23:59:58Z`.
- First block at or after Q4: `101,341,244`, timestamp `2026-10-01T00:00:00Z`.
- Q3-end block hash returned by both providers: `0x7c8e9a731e84c13701da2c43749a459615d07c6473e8ddca264b6f1caef51343`.

## Blockworks report page map (S-002)
| PDF page | Printed report page | Contents used |
|---:|---:|---|
| 3–4 | 2–3 | Executive summary; listing, holder, stablecoin, lending, trading and network figures |
| 5 | 4 | Management commentary; additional aggregate RWA values requiring definition reconciliation |
| 7 | 6 | Total Value Secured composition |
| 10–11 | 9–10 | Tokenized asset categories, holder addresses, circulating supply, stablecoin supply/distribution |
| 12 | 11 | DEX spot volume, tokenized-asset DEX category, institutional distribution |
| 13 | 12 | Lending deposits, borrows, utilization and comparison periods |

## Evidence rules
- Cite Blockworks for detailed report figures; cite Mantle's post only as the source of the public announcement.
- Label calculations as calculations from reported values.
- Do not treat one publisher repeating another publisher's metric as independent corroboration.
- Do not equate different RWA/tokenized-asset aggregates without matching definitions, coverage, and dates.
- Do not present contract-code presence as proof of listing, holders, trading, or liquidity.
