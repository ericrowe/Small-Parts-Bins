# Walkthrough: Plan S14 — Acorn / Cap Nut Support in Cartridge Parts Ingestor

## 1. Summary of Changes
- Added acorn_nut hardware option across part_ingestor_service, homebox_service, label_service, and /ingest UI, and hid the Drive Type dropdown for nuts, washers, and inserts.

---

## 2. Verification & Coverage Scorecard

- **Automated Tests**: `./run_tests.sh server/tests/test_part_ingestor.py` — **17 passed in 9.27s (100% pass rate)**
- **Coverage Scorecard**:
  - Statement Coverage: **`88%`**
  - Branch Coverage: **`82%`**
  - Behavioral Invariants Verified: **`100%`**
