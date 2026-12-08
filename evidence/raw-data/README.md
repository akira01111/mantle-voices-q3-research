# Raw Data Evidence

This folder is for original, unmodified source files and machine-readable evidence. Keep calculations and interpretations in `analysis/`.

## Source files reviewed for this research

### S-001 — Mantle official X post
- URL: https://x.com/Mantle_Official/status/2128806567718027315
- Published: December 4, 2026, 11:00:11 UTC (X page metadata).
- Retrieved: December 8, 2026; HTTP 200.
- The HTML capture is currently in the Codespaces audit-run folder and is **not tracked in this Git commit**.

### S-002 — Blockworks Q3 2026 report
- PDF URL: https://blockworks.com/api/investor-report/mantle-token-holder-report-q3-2026/pdf
- 19 pages; 6,117,054 bytes; PDF 1.7.
- SHA-256: `78fa9ae04e1e8d7e62224a3e7b843b39f4a99321f9f169ee3d21636e6f73e6f4`.
- Retrieved successfully on December 8, 2026 (HTTP 200).
- Text was extracted with `pypdf` to `/tmp/mantle-q3-2026-report-extracted.txt`.
- The PDF binary and extracted text are **not tracked in this Git commit**. The source URL, retrieval details, and checksum are recorded in `sources/source-register.md`.

## Preservation rules
1. Do not modify original source files after capture.
2. Record exact source URL, retrieval timestamp, content type, byte size, and SHA-256.
3. Keep screenshots with source URL, capture date, and page/claim context.
4. Put normalized tables and calculations outside this folder.
5. Do not describe temporary files under `/tmp` as repository-preserved evidence.
