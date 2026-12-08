# Raw Data Evidence

Store unmodified source extracts, downloaded datasets, API responses, and calculation inputs here.

For each item, record its source ID, retrieval date, snapshot date, format, and SHA-256 checksum where practical.

Do not overwrite original evidence with cleaned or transformed data. Put transformations and calculations in `analysis/`.

## December 8, 2026 collection status
- The Blockworks Q3 2026 PDF was downloaded from the PDF endpoint recorded as S-002. It is a 19-page PDF, 6,117,054 bytes, SHA-256 `78fa9ae04e1e8d7e62224a3e7b843b39f4a99321f9f169ee3d21636e6f73e6f4`.
- The selected Mantle official X post was captured successfully (HTTP 200); publication timestamp in page metadata is `2026-12-04T11:00:11Z`.
- The current xStocks Mantle API inventory and Q3 bytecode checkpoint were written to `/tmp` in the Codespaces environment, not into this repository. They are temporary local artifacts and must be copied into this directory with their checksums before they can be treated as repository-preserved evidence.
- Direct access to the Blockworks report landing page returned HTTP 429 / Vercel Security Checkpoint; that HTML response is not the report. The PDF endpoint was used successfully instead.
