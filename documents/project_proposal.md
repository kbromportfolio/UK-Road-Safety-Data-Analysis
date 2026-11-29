# UK Road Safety Data Analysis - Project Proposal

## 1. Project overview

This project analyses UK road collision data to identify patterns in crash severity, frequency, location, vehicle involvement, casualties, road conditions, weather, and time of day.

The analysis will use the project's notebooks to profile, clean, analyse, and visualise the available data, and will conclude with actionable findings and recommendations.

## 2. Objectives

- Assess data quality and document cleaning decisions.
- Explore collision patterns across time, location, road type, weather, and light conditions.
- Compare casualty and severity outcomes across collision contexts.
- Identify high-risk patterns that could inform prevention and road-safety strategies.
- Produce clear visual summaries and evidence-based recommendations.

## 3. Research questions

1. How has the number and severity of road collisions changed over time?
2. When and where do collisions occur most frequently?
3. Which road, weather, and light conditions are associated with severe outcomes?
4. How do vehicle and casualty counts vary between urban and rural areas?
5. Are any geographic areas or road types disproportionately represented in severe collisions?

## 4. Scope

### In scope

- Data profiling and validation.
- Cleaning and standardising source fields.
- Descriptive and exploratory analysis.
- Geospatial, temporal, and categorical visualisations.
- A summary of findings and recommendations.

### Out of scope

- Causal conclusions.
- Real-time traffic monitoring.
- Individual-driver identification or personally identifiable analysis.
- Operational deployment or policy implementation.

## 5. Data

The project expects UK road-safety collision data under `data/raw/`, with cleaned outputs under `data/cleaned/`. The data may include collision-level information such as date and time, location, severity, vehicle involvement, casualties, road conditions, weather, and light conditions.

Any supplied dataset will be documented in `data_dictionary.md` and reviewed using `data_quality_report.md`.

## 6. Methodology

1. Profile source files and confirm schemas and coverage.
2. Standardise column names and data types.
3. Handle missing, invalid, and duplicate records using transparent rules.
4. Engineer analysis fields where appropriate.
5. Conduct exploratory, temporal, geographic, and categorical analysis.
6. Build concise visualisations.
7. Translate observations into cautious findings and recommendations.

## 7. Deliverables

- Data profiling notebook.
- Data cleaning notebook.
- Exploratory analysis notebook.
- Visualisation notebook.
- Data dictionary.
- Data quality report.
- Project timeline.
- Findings and recommendations report.

## 8. Success criteria

- The source and cleaned datasets have documented schemas.
- Cleaning steps are reproducible and preserve source traceability.
- Key findings are supported by consistent aggregates and visualisations.
- Recommendations clearly distinguish observed patterns from unproven causal effects.
- Outputs are understandable to a non-specialist audience.

