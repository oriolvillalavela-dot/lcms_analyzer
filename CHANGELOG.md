# Changelog

All notable changes to this project will be documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
versioning follows [Semantic Versioning](https://semver.org/).

---

## [2.1.3] – 2025-04-24

### Added
- Per-sample MW table with numbered duplicate roles per sample.
- Dynamic number of chemical columns & role dropdowns in the mapping UI.

### Changed
- Product presence checks now handle numbered roles (`Prod1`, `SM2`, …).
- Safer joins for role display to avoid silent merge duplications.

---

## [2.1.0] – 2025-03

### Added
- Yield with internal standard (IS) calculation: concentration, obtained mg, expected mg, yield %.
- Manual yield override with persistent flag across light recomputes.
- Per-plate geometric-mean confidence scoring with manual override tick.

### Changed
- Confidence map uses a dedicated `render_confidence_map` visualisation.
- Role assignment now accepts numbered suffixes (`SM`, `SM2`, `Prod`, `Prod2`, …).

---

## [2.0.0] – 2025-01

### Added
- Automatic role assignment via RPT-confirmed masses (priority) with m/z top-5 fallback.
- Proximity-based MS linking for TAC peaks without an exact ID match.
- Streamlit fragment architecture to avoid full-page rerenders on control changes.
- Pie-chart breakdown of peak-area by role per well.

### Changed
- Replaced single-reaction-only flow with dual scope: **Single reaction** / **Plate** mode.
- Parser (`lcms_parser.py`) rewritten to extract sample, peak, and mass sub-tables from `.rpt` files.

---

## [1.0.0] – 2024

### Added
- Initial release: upload `.rpt`, view raw sample and peak tables, ZIP export.
