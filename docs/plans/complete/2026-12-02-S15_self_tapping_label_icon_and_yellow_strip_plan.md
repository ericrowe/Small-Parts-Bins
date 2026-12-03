# Plan S15: Self-Tapping Screw Pointed Label Icon & Blue/Yellow Two-Color Strip

## 1. Goal Description
Currently, the Label Generator renders Metric self-tapping screws with a blunt machine-bolt silhouette and solid Blue (`#0077CC`) styling. Following the established two-color bin convention (used by Green Nut/Washer bins), **Self-Tapping Screws** housed in **Yellow Specialty bins** should display:
1. A **pointed self-tapping screw** silhouette in `vector_icons.py` instead of a blunt bolt.
2. A **Blue (`#0077CC`)** top thread-system bar for Metric (or **Orange (`#E65100`)** for SAE) paired with a **Yellow (`#D4A017`)** bottom strip on Label A indicating the Yellow bin.
3. Automatic inference of `"self-tapping"` (and `"acorn"`) in `label_service.py` from Homebox item names/fields.

---

## 2. Architecture & Workflow Diagram

```mermaid
flowchart LR
    HB["Homebox Item<br/>'M3 × 12 mm Flat Head Self-Tapping Screw'"] -->|"Infer head='self_tapping', comp_type='self_tapping'"| LS["label_service.py<br/>Top Bar: #0077CC (Metric) / #E65100 (SAE)"]
    LS -->|"LabelData"| CL["canonical_label.py<br/>Top Bar (#0077CC/#E65100) + Bottom Strip (#D4A017 Yellow)"]
    CL -->|"comp_type='self_tapping'"| VI["vector_icons.py<br/>Pointed Self-Tapping Screw SVG"]
```

---

## 3. Code Modifications
- **[MODIFY]** [`hardware/labels/vector_icons.py`](../../../hardware/labels/vector_icons.py):
  - Add `comp_type in ("self_tapping", "wood")` branch in `get_component_icon_svg()` rendering a tapered, pointed self-tapping screw silhouette.
- **[MODIFY]** [`hardware/labels/canonical_label.py`](../../../hardware/labels/canonical_label.py):
  - Add `"acorn_nut"` to `is_nut` and add `is_self_tapping = comp_lower in ("self_tapping", "wood") or head_lower == "self_tapping"`.
  - Apply the two-color convention for `is_self_tapping`: top bar `#0077CC` (Metric) / `#E65100` (SAE) + `bottom_strip_color = "#D4A017"` (Yellow bin).
- **[MODIFY]** [`server/app/services/label_service.py`](../../../server/app/services/label_service.py):
  - In `homebox_bin_to_label_data()`, infer `("self_tapping", "self_tapping")` when `"self-tapping"` / `"self tapping"` / `"self_tapping"` appears in item metadata (and `("acorn_nut", "nut")` for `"acorn"`).
  - Ensure `comp_type == "self_tapping"` is preserved when `head == "self_tapping"`.
- **[MODIFY]** [`server/templates/label_batch_export.html`](../../../server/templates/label_batch_export.html):
  - Add `<option value="self_tapping" data-comp="self_tapping">🪛 Self-Tapping</option>` to the row hardware selector and include `self_tapping` in legend text.

---

## 4. Test Updates & Specifications
- **[MODIFY]** [`server/tests/test_part_ingestor.py`](../../../server/tests/test_part_ingestor.py):
  - `test_self_tapping_label_svg_uses_pointed_icon_and_blue_yellow_two_color`: Verifies `homebox_bin_to_label_data()` infers `head="self_tapping"` and `comp_type="self_tapping"`, `get_component_icon_svg("self_tapping", ...)` renders a pointed tip, and `generate_split_vertical_sheet_svg()` renders both `#0077CC` (Blue top bar) and `#D4A017` (Yellow bottom strip).

---

## 5. Documentation Updates
- `None required` (Label Generator visual convention extension reusing `/labels`).

---

## 6. Verification Plan
- **Automated Tests**:
  - `cd Parts-Database && ./run_tests.sh server/tests/test_part_ingestor.py server/tests/test_batch_label_generator.py`
- **Manual Verification**:
  - Open `http://tasker-pi.local:8090/labels`, preview `BIN-057`, `BIN-058`, or `BIN-059`, and confirm Label A shows a **Blue** top bar + **Yellow** bottom strip and Label B shows the **pointed self-tapping screw** icon + **Phillips (+)** drive.
