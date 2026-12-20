# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-20

First public release.

### Added

- Resampling of body-plan sectional areas (AP to FP, with a transom area) onto LWL stations using PCHIP, natural cubic spline or linear interpolation.
- Displacement and LCB from trapezoidal strip areas, with LWL/2 or LPP/2 as the midship reference.
- Optional area redistribution to a target LCB or a manual amplitude, in fixed-volume or forward-only mode.
- Optimizer for zone limits and peak positions with three criteria: smallest change, balanced, smoothest.
- Editable body-plan table with paste from a spreadsheet, sorting and validation.
- Area and ΔA charts with hover read-out, and a per-station results table.
- Copy to clipboard (final area, original area, full table) and CSV download, with point or comma decimals.
- English interface, light and dark themes.
