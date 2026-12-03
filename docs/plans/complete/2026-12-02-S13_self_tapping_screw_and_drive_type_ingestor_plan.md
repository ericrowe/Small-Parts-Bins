# Plan S13: Self-Tapping Screw Hardware Type, Drive Type Selector & Today's Homebox Record Backfill

## 1. Goal Description
The `/ingest` Cartridge Parts Ingestor currently lacks a **Self-Tapping Screw** hardware/head option and does not expose a **Drive Type** selector (`Hex`, `Phillips`, `Torx`, `Slotted`, `None`) in the UI, causing imported self-tapping Phillips flat-head screws to default to `Hex` drive and generic `Pan Head` / `Flat Head` classifications.

This plan:
1. Adds **`self_tapping`** (`Flat Head Self-Tapping Screw`) to the ingestor's hardware/head options, normalizer, Homebox display map, and SVG head/drive icon mappings.
2. Exposes a **Drive Type** selector (`grp-drive-${idx}`) in `/ingest` supporting `Hex`, `Phillips`, `Torx`, `Slotted`, and `None`, defaulting `self_tapping` to `Phillips` and forwarding `drive` to `/api/ingest/specs` and Homebox item creation.
3. Updates the 3 Homebox items imported today (`2026-12-02`) in `BIN-057`, `BIN-058`, and `BIN-059` via the Homebox REST API to reflect `Flat Head Self-Tapping Screw` and `Phillips` drive.

---

## 2. Architecture & Workflow Diagram

```mermaid
flowchart LR
    UI["/ingest UI<br/>Head: self_tapping + Drive: phillips"] -->|"POST /api/ingest/specs & commit"| Service["part_ingestor_service.py<br/>normalize_head_and_comp_type() + lookup_fastener_specs()"]
    Service -->|"HEAD_DISPLAY_NAMES + drive"| HB["homebox_service.py<br/>head_display_map + fields/notes"]
    Service -->|"head + drive"| Icons["vector_icons.py / label_service.py<br/>Flat Head + Phillips Drive SVG"]
    HB -->|"PUT /api/v1/entities/{id}"| Backfill["Update Today's 3 Items<br/>BIN-057, BIN-058, BIN-059"]
```

---

## 3. Code Modifications
- **[MODIFY]** [`server/app/services/part_ingestor_service.py`](../../../server/app/services/part_ingestor_service.py):
  - Add `"self_tapping": "Flat Head Self-Tapping Screw"` to `HEAD_DISPLAY_NAMES` and title mappings.
  - Add aliases (`"self_tapping"`, `"self-tapping"`, `"self tapping"`, `"self_tapping_screw"`) in `normalize_head_and_comp_type()` mapping to `("self_tapping", "bolt")`.
  - Ensure `lookup_fastener_specs(size, head, drive)` preserves explicit `drive` (e.g., `"phillips"`) and handles `self_tapping` cleanly.
- **[MODIFY]** [`server/app/services/homebox_service.py`](../../../server/app/services/homebox_service.py):
  - Add `"self_tapping": "Flat Head Self-Tapping Screw"` to `head_display_map` and record `Drive` cleanly for `phillips`, `torx`, `slotted`, `hex`, and `none`.
- **[MODIFY]** [`hardware/labels/vector_icons.py`](../../../hardware/labels/vector_icons.py):
  - Include `"self_tapping"` in `get_head_icon_svg()`'s flat/countersunk head branch so label SVGs render the conical flat-head profile alongside the existing `phillips` drive icon.
- **[MODIFY]** [`server/templates/ingest.html`](../../../server/templates/ingest.html):
  - Add `{ value: "self_tapping", label: "Self-Tapping Screw (Flat Head)", comp: "bolt", title: "Flat Head Self-Tapping Screw", defaultDrive: "phillips" }` to `HEAD_OPTIONS`.
  - Add `DRIVE_OPTIONS` (`hex`, `phillips`, `torx`, `slotted`, `none`) and a `Drive Type` `<select id="grp-drive-${idx}">` in each part variant card, wired to `onGroupSpecChange(idx, 'drive', this.value)` and saved in the commit payload.
- **Data Backfill (Homebox REST API on `tasker-pi.local:7745`)**:
  - Update the 3 items created on `2026-12-02` (`347eb9d0-7296-4207-a2aa-af98d865b23d` in `BIN-057`, `d7509f30-f9ea-478e-be71-7cb819e7df7f` in `BIN-058`, `60c29b80-417f-4951-aeb7-9956ca51fe6d` in `BIN-059`) to `Flat Head Self-Tapping Screw` with `Phillips` drive.

---

## 4. Test Updates & Specifications
- **[MODIFY]** [`server/tests/test_part_ingestor.py`](../../../server/tests/test_part_ingestor.py):
  - `test_self_tapping_head_normalization_and_specs`: Verifies `normalize_head_and_comp_type("self_tapping")` returns `("self_tapping", "bolt")` and `lookup_fastener_specs("M3", head="self_tapping", drive="phillips")` preserves `"phillips"` drive.
  - `test_ingest_html_renders_self_tapping_and_drive_selector`: Verifies `/ingest` renders `self_tapping`, `DRIVE_OPTIONS`, `phillips`, and `grp-drive-`.
  - `test_vector_icons_self_tapping_flat_head_and_phillips_drive`: Verifies `get_head_icon_svg("self_tapping", ...)` and `get_drive_icon_svg("phillips", ...)` return valid SVG markup.

---

## 5. Documentation Updates
- `None required` (Ingestor UI & Homebox metadata enhancement reusing existing `/ingest` and Homebox REST integration).

---

## 6. Verification Plan
- **Automated Tests**:
  - `cd Parts-Database && ./run_tests.sh server/tests/test_part_ingestor.py`
- **Manual Verification**:
  - Open `http://tasker-pi.local:8090/ingest` and confirm **Self-Tapping Screw (Flat Head)** and **Drive Type** (`Phillips`, `Hex`, `Torx`, `Slotted`) appear in the variant card.
  - Check `BIN-057`, `BIN-058`, and `BIN-059` in Homebox (`http://tasker-pi.local:7745`) to confirm the 3 imported screws show `Flat Head Self-Tapping Screw` and `Phillips` drive.
