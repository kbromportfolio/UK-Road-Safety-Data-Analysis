# UK Road Safety Data Analysis

## Phase 1 progress

**Source file confirmation (completed):** The raw data source is `data/raw/dft-road-casualty-statistics-collision-2025.csv`. It is a UTF-8 CSV file containing 101,525 data rows (plus the header), with a file size of approximately 19.35 MB. No additional raw source files were found.

**Version control setup (completed):** The project uses Git on the `main` branch and is connected to the GitHub remote `origin`. Standard Python, Jupyter, environment, editor, and operating-system files are excluded through `.gitignore`.

**Python environment and requirements (completed):** Created the project virtual environment in `.venv` and installed the packages listed in `requirements.txt`. Activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`; dependency imports and `pip check` passed.

**Schema, ranges, and date coverage (completed):** Profiled the raw CSV in `notebooks/01_data_profiling.ipynb`. It contains 101,525 rows and 44 columns. Parsed dates span 2025-01-01 to 2025-12-31 with no parse failures. The notebook records inferred column types, numeric ranges, and selected coded-value counts; sentinel values remain unchanged for the cleaning stage.

**Initial missing-value and duplicate checks (completed):** Found 8 explicit missing cells, all in the four coordinate columns across 2 records. No exact duplicate rows or repeated collision identifiers were found. Source `-1` codes are recorded separately from blanks in the profiling notebook and data quality report.

**Data dictionary (completed):** Updated `documents/data_dictionary.md` to match all 44 raw collision fields, their imported types, definitions, and key coding notes. Definitions and code mappings reference the official DfT 2025 data guide; fields without a documented mapping are flagged for confirmation.

## Phase 2 progress

**Standardise column names and data types (completed):** All 44 source names already use lowercase `snake_case`, so no renaming was needed. In `notebooks/02_data_cleaning.ipynb`, identifier fields are preserved as strings, `date` is parsed as `datetime64`, and `time` as elapsed time since midnight (`timedelta64`). Validation confirmed all 101,525 rows, column order, identifiers, and numeric codes are preserved.

**Invalid-record review (completed):** Checked documented fixed-category domains, identifiers, date/year consistency, time range, counts, road numbers, and severity-adjustment probabilities. No violations were found, so no records were removed or corrected. The 2 records with missing coordinates are retained; precise geographic boundary validation remains pending.

**Missing values, duplicates, and cleaned export (completed):** 
Confirmed no duplicate rows or repeated collision identifiers. The 2 coordinate-incomplete records are retained and preserved as blanks for non-geographic analysis. Ten derived fields were added, and the cleaned 101,525-row, 54-column collision dataset was exported to `data/cleaned/dft-road-casualty-statistics-collision-2025-cleaned.csv`.

**Phase 3 - Exploratory and statistical analysis (completed):** Populated `notebooks/03_data_analysis.ipynb` with temporal, urban/rural, severity, condition, casualty, and categorical-association summaries. It recorded 1453 fatal, 25191 serious, and 74881 slight collisions, with supporting metrics exported to `reports/`.

**Phase 4 - Visualisation (completed):** Populated and executed `notebooks/04_data_visualisation.ipynb`. Exported six figures to `images/` covering monthly and weekday collisions, severity distribution, urban/rural severity share, weather profiles, and mapped collision locations.

**Phase 5 - Reporting (completed):** Completed `reports/findings_and_recommendations.md` with validated descriptive findings, cautious recommendations for further analysis, and explicit data limitations.

## Final review

**Results cross-check (completed):** Numerical findings in [the findings and recommendations report](reports/findings_and_recommendations.md) were verified against the supporting CSV metrics and cleaned dataset. The review covered overall and severity totals, monthly and weekday results, urban–rural comparisons, time bands, road types, and road and environmental conditions. No discrepancies were identified. Time-band figures were checked directly against the cleaned dataset, as no separate time-band CSV is exported. These findings are descriptive and do not establish causation or exposure-adjusted risk.