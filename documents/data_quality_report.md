# UK Road Safety Data Analysis - Data Quality Report

## 1. Review status

**Status:** Not yet assessed because raw data has not been supplied to the repository.

This report defines the checks to run and should be updated after profiling the source files.

## 2. Data sources

Record the source name, publication, extraction date, geographic coverage, and time period for every file placed in `data/raw/`.

| Source file | Format | Period | Coverage | Record count | Notes |
|---|---|---|---|---:|---|
| To be completed | CSV / XLSX / other | To be completed | To be completed | To be completed | No raw files supplied |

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
| Missing collision identifiers | Count null or malformed identifiers | High | Pending |
| Missing severity | Count null, unknown, or invalid values | High | Pending |
| Missing date or time | Count invalid or absent values | High | Pending |
| Missing geographic coordinates | Count null, zero, and out-of-range values | High | Pending |
| Missing vehicle or casualty counts | Compare nulls and invalid negatives | High | Pending |
| Missing environmental fields | Count unknown and null values by field | Medium | Pending |

## 5. Validity checks

| Check | Expected rule | Status |
|---|---|---|
| Severity | Expected category values or documented source codes | Pending |
| Date | Parseable and within the documented data period | Pending |
| Time | Within 00:00-23:59 after parsing | Pending |
| Latitude | Within the plausible UK geographic range | Pending |
| Longitude | Within the plausible UK geographic range | Pending |
| Vehicle count | Integer greater than or equal to zero | Pending |
| Casualty count | Integer greater than or equal to zero | Pending |
| Speed limit | Integer in a documented set or null | Pending |

## 6. Consistency checks

- Reconcile collision-level casualty totals with casualty table rows where available.
- Reconcile collision-level vehicle totals with vehicle table rows.
- Verify unique collision identifiers within the intended unit of data.
- Compare the same source codes across related files.
- Investigate duplicate date/location/severity combinations.
- Check for out-of-sequence or implausible dates.

## 7. Duplicate policy

Exact duplicate rows should be investigated before removal. Candidate duplicates should be assessed using the collision identifier and other stable source fields. Any removed rows must be counted and documented in the cleaning notebook.

## 8. Missing-value policy

Unknown or not-recorded categories should be preserved separately from genuine missing values where the source distinguishes them. Missing values should not be interpreted as a category or replaced with zero unless the cleaning notebook provides a documented reason.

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
| Raw row count | Pending | Pending | To be recorded |
| Removed duplicates | Pending | Pending | To be recorded |
| Removed invalid records | Pending | Pending | To be recorded |
| Cleaned row count | Pending | Pending | To be recorded |
| Missing coordinate rows | Pending | Pending | To be recorded |

## 11. Limitations

The quality findings are not yet available. Reported data may omit unreported collisions, reflect changes in reporting definitions over time, and contain geographic or category uncertainty. The project should avoid using correlation or descriptive differences as evidence of causation.
