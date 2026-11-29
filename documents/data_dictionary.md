# UK Road Safety Data Analysis - Data Dictionary

## Purpose

This dictionary defines common collision-analysis fields. Actual source columns and labels must be confirmed once the raw datasets are available. Names shown here may differ across UK STATS19 releases and file formats.

## Core collision fields

| Field | Data type | Description | Example values |
|---|---|---|---|
| Accident_Index | Text | Unique identifier for a reported collision | Dataset-dependent |
| Accident_Year | Integer | Calendar year of the collision | 2020-2024 |
| Accident_Severity | Category | Severity reported by the police | Fatal; Serious; Slight |
| Date | Date | Date of the collision | YYYY-MM-DD |
| Time | Time | 24-hour time of the collision | HH:MM |
| Day_of_Week | Category | Day on which the collision occurred | Monday-Sunday |
| Number_of_Vehicles | Integer | Number of vehicles involved | 0 or positive integer |
| Number_of_Casualties | Integer | Number of casualties involved | 0 or positive integer |
| Longitude | Decimal | East-west geographic coordinate | Dataset-dependent |
| Latitude | Decimal | North-south geographic coordinate | Dataset-dependent |

## Location and road fields

| Field | Data type | Description | Example values |
|---|---|---|---|
| 1st_Road_Class | Category | Classification of the first road involved | Motorway; A; B; C; Unclassified |
| 1st_Road_Number | Integer or text | Number of the first road involved | 1; A1 |
| Road_Type | Category | Physical road layout | Roundabout; Single carriageway; Dual carriageway |
| Speed_limit | Integer | Posted or applicable speed limit | 20-70 mph, where present |
| Urban_or_Rural_Area | Category | Area classification | Urban; Rural |
| Junction_Detail | Category | Junction type | Dataset-specific labels |
| Junction_Control | Category | Type of junction control | Automatic; Stop; Give way; None |

## Environmental fields

| Field | Data type | Description | Example values |
|---|---|---|---|
| Light_Conditions | Category | Lighting conditions at the collision | Daylight; Darkness with/without lighting |
| Weather_Conditions | Category | Weather reported for the collision | Fine; Rain; Snow; Fog |
| Road_Surface_Conditions | Category | Surface condition | Dry; Wet; Snow; Ice |

## Vehicle and casualty fields

| Field | Data type | Description |
|---|---|---|
| Vehicle_Type | Category | Type of vehicle involved |
| Vehicle_Reference | Integer | Identifier linking a vehicle to its collision |
| Casualty_Reference | Integer | Identifier linking a casualty to its collision |
| Casualty_Severity | Category | Severity of the casualty outcome |
| Casualty_Class | Category | Casualty type, such as driver or passenger |
| Sex_of_Casualty | Category | Reported sex of the casualty |
| Age_of_Casualty | Integer | Reported age of the casualty |
| Age_Band_of_Casualty | Category | Grouped casualty age band |

## Derived fields

| Field | Data type | Derivation |
|---|---|---|
| Collision_Hour | Integer | Hour extracted from the collision time |
| Collision_Month | Integer | Month extracted from the collision date |
| Collision_Year | Integer | Year extracted from the collision date |
| Collision_Day | Text | Named weekday derived from the date |
| Is_Fatal | Boolean | True when severity is Fatal |
| Is_Serious_or_Fatal | Boolean | True when severity is Serious or Fatal |

## Data conventions

- Dates and times should be stored as explicit date/datetime types in cleaned outputs.
- Numeric fields should not contain sentinels that represent missing values.
- Category codes should be mapped to readable labels and retain source codes when useful.
- Missing values should remain distinguishable from valid zero values.
- Source and cleaned column mappings should be documented in the cleaning notebook.

