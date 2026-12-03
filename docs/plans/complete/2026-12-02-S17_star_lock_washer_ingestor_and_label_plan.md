# Plan S17: External Tooth Star Lock Washer Support in Ingestor & Label Generator

## 1. Goal Description
The `/ingest` Cartridge Parts Ingestor and `/labels` Batch Label Generator currently support Flat, Fender, and Split Lock washers, but lack an **External Tooth Star Lock Washer** (`star_washer`) option. This plan adds `star_washer` end-to-end across normalization, Homebox metadata, toothed star-washer SVG rendering, Green-strip two-color labels, and both the `/ingest` and `/labels` UIs.

---

## 2. Architecture & Workflow Diagram

```mermaid
flowchart LR
    UI["/ingest UI<br/>Head: star_washer (External Tooth Star Lock Washer)"] -->|"comp_type='washer', drive hidden"| Service["part_ingestor_service.py<br/>WASHER_HEAD_TYPES + normalize_head_and_comp_type()"]
    Service -->|"Green strip + Metric/SAE bar"| HB["homebox_service.py & label_service.py<br/>head='star_washer', comp_type='washer'"]
    HB -->|"LabelData"| Icons["canonical_label.py & vector_icons.py<br/>External Tooth Star Washer SVG"]
```

---

## 3. Code Modifications
- **[MODIFY]** [`server/app/services/part_ingestor_service.py`](../../../server/app/services/part_ingestor_service.py):
  - Add `"star_washer"` to `WASHER_HEAD_TYPES` and `"star_washer": "External Tooth Star Lock Washer"` to `HEAD_DISPLAY_NAMES`.
  - Add `"star"`, `"star_washer"`, `"star washer"`, `"external_tooth"`, `"external tooth"`, and `"star_lock_washer"` aliases to `normalize_head_and_comp_type()`.
- **[MODIFY]** [`server/app/services/homebox_service.py`](../../../server/app/services/homebox_service.py):
  - Add `"star_washer": "External Tooth Star Lock Washer"` to `head_display_map`, include `"star_washer"` in washer `comp_type` detection, and infer `head_detected = "star_washer"` in `_extract_cartridge_specs_from_homebox_bin()`.
- **[MODIFY]** [`server/app/services/label_service.py`](../../../server/app/services/label_service.py):
  - Infer `("star_washer", "washer")` in `_infer_head_and_comp_from_blob()` when `"star"` or `"external tooth"` appears.
- **[MODIFY]** [`hardware/labels/vector_icons.py`](../../../hardware/labels/vector_icons.py) & [`hardware/labels/canonical_label.py`](../../../hardware/labels/canonical_label.py):
  - Render a toothed star lock washer SVG (`part-illustration-star-washer`) in `vector_icons.py` and include `"star_washer"` in `is_washer` in `canonical_label.py`.
- **[MODIFY]** [`server/templates/ingest.html`](../../../server/templates/ingest.html) & [`server/templates/label_batch_export.html`](../../../server/templates/label_batch_export.html):
  - Add **External Tooth Star Lock Washer** (`star_washer`) to `HEAD_OPTIONS`, `isWasher`/`allWashers`, and `<select class="row-head">` on `/labels`.

---

## 4. Test Updates & Specifications
- **[MODIFY]** [`server/tests/test_part_ingestor.py`](../../../server/tests/test_part_ingestor.py):
  - `test_star_washer_normalization_icons_and_ui`: Verifies `normalize_head_and_comp_type("star_washer") == ("star_washer", "washer")`, `homebox_bin_to_label_data()` infers `star_washer`, `generate_split_vertical_sheet_svg()` renders `part-illustration-star-washer` + `#2E7D32`, and `/ingest` + `/labels` include `star_washer`.

---

## 5. Documentation Updates
- `None required` (Fastener subtype extension reusing `/ingest` and `/labels`).

---

## 6. Verification Plan
- **Automated Tests**:
  - `cd Parts-Database && ./run_tests.sh server/tests/test_part_ingestor.py server/tests/test_batch_label_generator.py`
- **Manual Verification**:
  - Open `http://tasker-pi.local:8090/ingest`, select **External Tooth Star Lock Washer**, verify ID/OD fields and hidden Drive Type, save to Homebox, and preview its label on `http://tasker-pi.local:8090/labels`.
