# Plan S14: Acorn / Cap Nut Support in Cartridge Parts Ingestor

## 1. Goal Description
The `/ingest` Cartridge Parts Ingestor supports Hex Nuts, Nyloc Lock Nuts, Flange Nuts, Square Nuts, and T-Nuts, but lacks an **Acorn / Cap Nut** (`acorn_nut`) hardware option. This plan adds `acorn_nut` end-to-end across normalization, Homebox metadata, label/SVG rendering, and the `/ingest` UI.

---

## 2. Architecture & Workflow Diagram

```mermaid
flowchart LR
    UI["/ingest UI<br/>Head: acorn_nut (Acorn / Cap Nut)"] -->|"comp_type='nut', drive='none'"| Service["part_ingestor_service.py<br/>NUT_HEAD_TYPES + normalize_head_and_comp_type()"]
    Service -->|"Wrench flats + nuts_washers"| HB["homebox_service.py<br/>head_display_map['acorn_nut']"]
    Service -->|"nut"| Labels["label_service.py & vector_icons.py<br/>Acorn Nut Label & SVG"]
```

---

## 3. Code Modifications
- **[MODIFY]** [`server/app/services/part_ingestor_service.py`](../../../server/app/services/part_ingestor_service.py):
  - Add `"acorn_nut"` to `NUT_HEAD_TYPES` and `"acorn_nut": "Acorn Nut"` to `HEAD_DISPLAY_NAMES`.
  - Add `"acorn"`, `"acorn_nut"`, `"acorn nut"`, `"cap_nut"`, `"cap nut"`, and `"dome_nut"` aliases to `normalize_head_and_comp_type()`.
- **[MODIFY]** [`server/app/services/homebox_service.py`](../../../server/app/services/homebox_service.py):
  - Add `"acorn_nut": "Acorn Nut"` to `head_display_map` and include `"acorn_nut"` in the nut `comp_type` check.
- **[MODIFY]** [`server/app/services/label_service.py`](../../../server/app/services/label_service.py):
  - Infer `("acorn_nut", "nut")` when `"acorn"` or `"cap nut"` appears in label metadata.
- **[MODIFY]** [`server/templates/ingest.html`](../../../server/templates/ingest.html):
  - Add `{ value: "acorn_nut", label: "Acorn / Cap Nut", comp: "nut", title: "Acorn Nut", defaultDrive: "none" }` to `HEAD_OPTIONS`.
  - Include `"acorn_nut"` in `isNut` / `allNuts` checks and summary label formatting (`Acorn Nut`).

---

## 4. Test Updates & Specifications
- **[MODIFY]** [`server/tests/test_part_ingestor.py`](../../../server/tests/test_part_ingestor.py):
  - `test_acorn_nut_normalization_specs_and_ui`: Verifies `normalize_head_and_comp_type("acorn") == ("acorn_nut", "nut")`, `lookup_fastener_specs("M4", head="acorn_nut")` returns `tool_key == "7.0 mm"` and `category_id == "nuts_washers"`, and `/ingest` renders `acorn_nut`.

---

## 5. Documentation Updates
- `None required` (Ingestor hardware subtype extension reusing existing `/ingest` and Homebox workflows).

---

## 6. Verification Plan
- **Automated Tests**:
  - `cd Parts-Database && ./run_tests.sh server/tests/test_part_ingestor.py`
- **Manual Verification**:
  - Open `http://tasker-pi.local:8090/ingest`, select **Acorn / Cap Nut**, verify Drive Type defaults to `None` and Wrench/Socket Flats populates cleanly, and save to Homebox.
