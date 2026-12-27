# TRU Lifeline

**Offline · Non-LLM · Source-bound survival + first-aid engine**

One self-contained HTML file. Zero network at runtime. Zero telemetry. Zero generated content.

**Live:** https://splashdown1.github.io/tru-lifeline/

When the network is gone, the knowledge that keeps a body alive must already be in the file.

## Design constraints
- Deterministic lanes only — never generates
- Every answer quotes the source paragraph verbatim with full provenance (manual + chapter + paragraph)
- Honest gap when no source entry exists (safety feature, not a UX flaw)
- No OCR guess-correction of doses, ratios, times, or temperatures — QA-flagged instead
- Fully offline after the file is saved

## Sources (public domain)

| Source | Edition | Licence |
|--------|---------|---------|
| FM 21-76 *Survival* | Dept. of the Army, 1970 (23 chapters + appendices) | US Government work |
| FM 21-11 *First Aid for Soldiers* | Dept. of the Army, June 1976 | US Government work |

## What is inside
- FM 21-11 → 120 paragraph records (12 chapters)
- FM 21-76 → 443 section records (23 chapters)
- Packs: 563 topics, 125 procedures, 121 terms, 63 danger entries (26 snake species)

Route map: STATE → READER → CALC → DEFINE → DANGER → PROCEDURE → TOPIC → TOPIC-FUZZY → GAP

## Build & verification
Full reproducible pipeline is in this repo:
- `ingest/extract_fm2111.py`, `ingest/extract_fm2176.py` — segment raw dumps with QA flags
- `ingest/build_packs.py` — lane packs
- `engine/build.py` — assemble the single-file HTML (stampable build)
- `engine/sweep.py` — 28 golden-query regression sweep

Release of record: `tru-lifeline.html` = `index.html`, sha256 `e8675bd59f4209b1…` (built 2026-10-02). Verify via the in-app ABOUT panel.
