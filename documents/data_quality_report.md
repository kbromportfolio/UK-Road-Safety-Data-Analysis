# UK Road Safety Data Analysis - Data Quality Report

## 1. Review status

**Status:** Initial profiling and rule-based validation completed for the supplied collision-level 2025 CSV. High-cardinality code lookups, the `enhanced_severity_collision` mapping, and precise geographic boundary validation remain pending.

The initial row-level checks are documented below and in `notebooks/01_data_profiling.ipynb`; validation rules and results are in `notebooks/02_data_cleaning.ipynb`. Types and derived fields have been added in the cleaning notebook. No source rows or values were removed or corrected, and the cleaned file is available in `data/cleaned/`.

## 2. Data sources

Record the source name, publication, extraction date, geographic coverage, and time period for every file placed in `data/raw/`.

| Source file | Format | Period | Coverage | Record count | Notes |
|---|---|---|---|---:|---|
| `dft-road-casualty-statistics-collision-2025.csv` | UTF-8 CSV | 2025 | Great Britain (DfT open data) | 101,525 | Collision-level table; 44 columns |

## 3. Planned structural checks

- Confirm whether the files contain collision, vehicle, and casualty tables.
- Compare source schemas across years.
- Verify collision identifiers and referential links.
- Check for unexpectedly empty columns.
- Identify encoding, delimiter, and date-format issues.
- Confirm whether the dataset represents the full UK or a limited region.

## 4. Completeness checks

| Check | Method | Severity | Status |
|---|---|---|---|
| Missing collision identifiers | Count null or malformed identifiers | High | 0 explicit blanks; `collision_index` is unique |
| Missing severity | Count null, unknown, or invalid values | High | 0 explicit blanks; all values are valid DfT severity codes |
| Missing date or time | Count invalid or absent values | High | 0 explicit blanks; all dates parsed in 2025 |
| Missing geographic coordinates | Count null, zero, and out-of-range values | High | 2 records missing all four coordinate fields (8 blank cells) |
| Missing vehicle or casualty counts | Compare nulls and invalid negatives | High | 0 explicit blanks in either count field |
| Missing environmental fields | Count unknown and null values by field | Medium | 0 explicit blanks in reviewed environmental fields; source codes need interpretation |

### Initial findings

- The file contains 101,525 records and 44 columns.
- There are 8 explicit missing cells: 2 each in `location_easting_osgr`, `location_northing_osgr`, `longitude`, and `latitude`. They occur on collision records `2025622500721` and `2025622500752`.
- No exact duplicate rows were found. Neither `collision_index` nor `collision_ref_no` has duplicate values.
- Numeric `-1` codes occur in 18 fields; `local_authority_district` is `-1` for every record. These coded values are distinct from blank cells and require source-code interpretation before cleaning.
- No rows have been removed or changed. Full `-1` counts are available in the profiling notebook.

## 5. Validity checks

| Check | Expected rule | Status |
|---|---|---|
| Severity | Expected category values or documented source codes | All 101,525 values are in the DfT set {1, 2, 3} |
| Date | Parseable and within the documented data period | All 101,525 dates parsed; range is 2025-01-01 to 2025-12-31 |
| Time | Within 00:00-23:59 after parsing | All 101,525 values match the source `HH:MM` format and are within one day |
| Latitude | Within the plausible UK geographic range | 2 records have missing coordinates; precise boundary validation pending |
| Longitude | Within the plausible UK geographic range | 2 records have missing coordinates; precise boundary validation pending |
| Vehicle count | Integer greater than or equal to one for a recorded collision | No non-positive values found |
| Casualty count | Integer greater than or equal to one for a recorded personal-injury collision | No non-positive values found |
| Speed limit | Integer in a documented set or null | All values are in the DfT documented code set |

## 6. Consistency checks

- Reconcile collision-level casualty totals with casualty table rows where available.
- Reconcile collision-level vehicle totals with vehicle table rows.
- Verify unique collision identifiers within the intended unit of data.
- Initial check: `collision_index` and `collision_ref_no` are unique; no exact duplicate rows were found.
- Compare the same source codes across related files.
- Investigate duplicate date/location/severity combinations.
- Check for out-of-sequence or implausible dates.

## 7. Duplicate policy

Exact duplicate rows should be investigated before removal. Candidate duplicates should be assessed using the collision identifier and other stable source fields. Initial check found no exact duplicates or repeated collision identifiers; no rows were removed. Any later removals must be counted and documented in the cleaning notebook.

## 8. Missing-value policy

Unknown or not-recorded categories should be preserved separately from genuine missing values where the source distinguishes them. The 8 blank coordinate cells are distinct from coded values such as `-1`; do not recode sentinel values until their source meaning is confirmed. Missing values should not be interpreted as a category or replaced with zero unless the cleaning notebook provides a documented reason.

## 9. Geographic quality

Coordinate validation should use:

- A valid numeric format.
- A UK-relevant coordinate range.
- Exclusion or review of values that are null, zero, or clearly outside the expected area.
- Appropriate handling of restricted or unavailable location data.

## 10. Cleaning log

Update this section after the cleaning notebook runs.

| Metric | Initial | After cleaning | Rule or notebook |
|---|---:|---:|---|
| Raw row count | 101,525 | 101,525 | `01_data_profiling.ipynb` |
| Removed duplicates | 0 found; none removed | 0 removed | `01_data_profiling.ipynb` |
| Removed invalid records | 0 identified; none removed | 0 removed | `02_data_cleaning.ipynb` |
| Cleaned row count | 101,525 | 101,525 | `02_data_cleaning.ipynb` |
| Missing coordinate rows | 2 | 2 retained | `02_data_cleaning.ipynb` |

## 11. Limitations

These are initial checks of the supplied file; source metadata and coded-value definitions still need confirmation. Reported data may omit unreported collisions, reflect changes in reporting definitions over time, and contain geographic or category uncertainty. The project should avoid using correlation or descriptive differences as evidence of causation.
