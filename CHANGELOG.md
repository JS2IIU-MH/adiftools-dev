# Changelog

All notable changes to this project are documented in this file.

The format is inspired by Keep a Changelog.

## [Unreleased]

### Changed

- Declared `python_requires >= 3.11` (the code uses `datetime.UTC`, which was added in Python 3.11) and added the Python 3.14 classifier.
- Trimmed runtime dependencies to `numpy`, `pandas`, `matplotlib`, and `geographiclib`. Test tools (`iniconfig`, `pluggy`) and unused packages (`six`, `pytz`, `python-dateutil`, `tzdata`) are no longer installed with adiftools.
- Added the `excel` extra (`pip install "adiftools[excel]"`) for `to_excel`, which needs `openpyxl`.
- Replaced `DataFrame.set_index(..., inplace=True)` in `monthly_qso`, which is deprecated in pandas 3.1.

### Fixed

- `monthly_qso` and `monthly_band_qso` no longer modify the DataFrame passed to them. Before this fix, calling `plot_monthly` and then `to_adi` wrote `QSO_DATE` as `YYYY-MM`.
- `to_adi` skips missing fields instead of writing the text `nan`.
- Fallback imports now catch `ImportError` as intended (`except ModuleNotFoundError or ImportError` only caught `ModuleNotFoundError`).

### Notes

- With pandas 3.x, text columns use the new string dtype and the `timestamp` column has microsecond resolution (`datetime64[us]`). A pickle file written with pandas 3.x cannot be read with pandas 2.x.

## [0.1.12] - 2026-05-07

### Added

- Added support for multiline ADIF records where one QSO record spans multiple lines and ends with `<EOR>` (for example, QRZ.com exports).
- Added tests for QRZ multiline parsing and consistency across `read_adi`, `read_adi_streaming`, and `read_adi_parallel`.

### Changed

- Unified record parsing flow for `read_adi`, `read_adi_streaming`, and `read_adi_parallel` around `<EOR>`-based record assembly.
- Improved header boundary handling with preferred `<EOH>` detection and backward-compatible fallback behavior.
- Updated package metadata version to 0.1.12.

### Fixed

- Fixed parsing behavior that previously required `CALL` and `<EOR>` to appear on the same line.
- Fixed potential parallel parsing boundary issues caused by line-based chunk splitting.

### Known Constraints

- Incomplete ADIF records without a terminating `<EOR>` marker are skipped.
- Parsed field values are normalized to uppercase to preserve backward compatibility.

Reference: [docs/ReleaseNote_v0.1.12.md](docs/ReleaseNote_v0.1.12.md)

## [0.1.11] - 2026-05-05

### Changed

- Removed import-time Matplotlib backend override from `adifgraph` to preserve active notebook backends (Kaggle/Jupyter compatibility).

### Fixed

- Fixed issue where importing `adiftools` could disable inline plotting by forcing the `Agg` backend.

Reference: [docs/ReleaseNote_v0.1.11.md](docs/ReleaseNote_v0.1.11.md)

## [0.1.10] - 2025-12-31

### Changed

- Improved ADIF record detection to be order-agnostic and case-insensitive across normal, streaming, and parallel readers.

### Fixed

- Fixed issue where records could be ignored when `CALL` was not at the start of the record line.

Reference: [docs/ReleaseNote_v0.1.10.md](docs/ReleaseNote_v0.1.10.md)

## Earlier Releases

- 0.1.9: [docs/ReleaseNote_v0.1.9.md](docs/ReleaseNote_v0.1.9.md)
- 0.1.8: [docs/ReleaseNote_v0.1.8.md](docs/ReleaseNote_v0.1.8.md)
