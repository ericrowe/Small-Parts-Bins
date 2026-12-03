# Plan S16: Two-Line SAE Thread Size & Pitch Layout on Label A Top Color Bar

## 1. Goal Description
On the narrow `10.0 mm` vertical split Label A, SAE thread designations containing both diameter and TPI pitch on a single line (e.g. `#8-32`, `1/4"-20`, `3/8"-16`) get compressed horizontally inside the top color bar. Splitting SAE thread strings into two lines inside the top color bar—major size (`#8`, `3/8"`, `1/4"`) on the top row and pitch (`-32`, `-20`, `-16`) on the second row—dramatically improves legibility at a glance.

---

## 2. Architecture & Workflow Diagram

```mermaid
flowchart LR
    Size["size_text<br/>(e.g. '#8-32', '3/8\"-16')"] -->|"Regex split on hyphenated SAE pitch"| Split["Top Line: '#8' / '3/8\"'<br/>Second Line: '-32' / '-16'"]
    Split -->|"y = 4.35 (bold 4.0pt) + y = 7.75 (bold 2.5pt)"| Bar["Label A Top Color Bar<br/>(Orange #E65100)"]
    Metric["Metric size_text (e.g. 'M3')"] -->|"No split"| Single["Single Centered Line<br/>y = 6.25 (4.6pt)"]
```

---

## 3. Code Modifications
- **[MODIFY]** [`hardware/labels/canonical_label.py`](../../../hardware/labels/canonical_label.py):
  - Add helper `_split_sae_size_and_pitch(size_text: str) -> Optional[tuple[str, str]]` matching SAE sizes like `#8-32`, `#10-24`, `1/4"-20`, `3/8"-16` and returning `(major, f"-{pitch}")`.
  - In `generate_split_vertical_sheet_svg()`, when `_split_sae_size_and_pitch(size_text)` matches, render the major size on the top row (`y=4.35`, `base_font_size=4.00`) and the pitch (`-32`, `-16`, etc.) on the second line (`y=7.75`, `base_font_size=2.55`) inside Label A's top color bar.

---

## 4. Test Updates & Specifications
- **[MODIFY]** [`server/tests/test_batch_label_generator.py`](../../../server/tests/test_batch_label_generator.py):
  - `test_sae_label_renders_two_line_size_and_pitch`: Verifies `#8-32` and `3/8"-16` render as two separate `<text>` elements (`#8` + `-32`, `3/8"` + `-16`) inside Label A's top color bar, while Metric `M3` remains single-line.

---

## 5. Documentation Updates
- `None required` (Label A typography improvement in `canonical_label.py`).

---

## 6. Verification Plan
- **Automated Tests**:
  - `cd Parts-Database && ./run_tests.sh server/tests/test_batch_label_generator.py server/tests/test_part_ingestor.py`
- **Manual Verification**:
  - Open `http://tasker-pi.local:8090/labels`, preview `BIN-063` (`#8-32`), and confirm `#8` appears on the top row and `-32` appears on the second row inside the Orange top bar.
