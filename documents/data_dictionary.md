# UK Road Safety Data Analysis - Data Dictionary

## Scope and source

This dictionary describes the collision-level source file `data/raw/dft-road-casualty-statistics-collision-2025.csv`. It contains 101,525 records and 44 source fields. The supplied repository contains no vehicle-level or casualty-level table, so this document does not define fields from those tables.

The Department for Transport describes the open data as police-reported personal-injury road collisions in Great Britain. The type column below records the type inferred by pandas when the raw CSV was profiled; it is not a recommendation for the cleaned dataset.

| Reference | Source |
|---|---|
| Open data publication | [DfT Road safety open data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) |
| Field definitions and code labels | [2025 open dataset data guide](https://assets.publishing.service.gov.uk/media/6ab2a71d997a4b2950cced58/dft-road-casualty-statistics-road-safety-open-dataset-data-guide-2025.xlsx) |
| Severity adjustment definitions | [DfT severity adjustment guidance](https://assets.publishing.service.gov.uk/media/691c644021ef5aaa6543eef0/dft-road-casualty-statistics-severity-adjustment-figure-guidance.docx) |

## Identifiers, event details, and counts

| Source field | Inferred type | Definition and coding notes |
|---|---|---|
| `collision_index` | `object` | Unique collision identifier formed from `collision_year` and `collision_ref_no`; use this to link collision records across years and to vehicle/casualty tables. |
| `collision_year` | `int64` | Calendar year of the collision. All supplied records are for 2025. |
| `collision_ref_no` | `object` | Police reference for a collision within a year; not guaranteed unique across years. |
| `collision_severity` | `int64` | Police-reported collision severity: 1 fatal, 2 serious, 3 slight. |
| `number_of_vehicles` | `int64` | Number of vehicles involved in the collision. |
| `number_of_casualties` | `int64` | Number of casualties involved in the collision. |
| `date` | `object` | Collision date, supplied as `DD/MM/YYYY`; parsed range is 2025-01-01 through 2025-12-31. |
| `day_of_week` | `int64` | Day code: 1 Sunday, 2 Monday, 3 Tuesday, 4 Wednesday, 5 Thursday, 6 Friday, 7 Saturday. |
| `time` | `object` | Collision time in 24-hour `HH:MM` format; the source guide notes null when unknown. |

## Location and administrative areas

| Source field | Inferred type | Definition and coding notes |
|---|---|---|
| `location_easting_osgr` | `float64` | Ordnance Survey grid easting for the collision location; null when not known. |
| `location_northing_osgr` | `float64` | Ordnance Survey grid northing for the collision location; null when not known. |
| `longitude` | `float64` | Geographic longitude of the collision location; null when not known. |
| `latitude` | `float64` | Geographic latitude of the collision location; null when not known. |
| `police_force` | `int64` | Coded police force responsible for recording the collision; use the DfT code list for labels. |
| `local_authority_district` | `int64` | Legacy local authority district code. It is `-1` for every record in this file, so it does not identify a district here. |
| `local_authority_ons_district` | `object` | Office for National Statistics local authority district code associated with the collision. |
| `local_authority_highway` | `object` | Coded local highway authority associated with the collision; labels are in the DfT guide. |
| `local_authority_highway_current` | `object` | Highway authority code mapped to the latest ONS boundaries using the recorded collision location; introduced with 2024 data. |
| `lsoa_of_accident_location` | `object` | Lower Layer Super Output Area code for the collision location; the DfT guide notes this field covers England and Wales. |

## Road and junction details

| Source field | Inferred type | Definition and coding notes |
|---|---|---|
| `first_road_class` | `int64` | Class of the first road: 1 motorway, 2 A(M), 3 A, 4 B, 5 C, 6 unclassified; `-1` means data missing or out of range. |
| `first_road_number` | `int64` | Number of the first road. `0` is used for C or unclassified roads without an official number; `-1` means unknown. |
| `road_type` | `int64` | Road layout code: 1 roundabout, 2 one-way street, 3 dual carriageway, 6 single carriageway, 7 slip road, 9 unknown; the guide also defines 12 (one-way street/slip road) and `-1` (missing or out of range). |
| `speed_limit` | `int64` | Posted speed limit in miles per hour. The guide lists 20, 30, 40, 50, 60, and 70 as valid public-highway limits, with 99 for unknown self-reported values and `-1` for missing or out of range. |
| `junction_detail_historic` | `int64` | Junction detail recorded under the 2011 STATS19 specification or earlier; retained as a historic coded field. |
| `junction_detail` | `int64` | Junction detail recorded or converted under the 2024 STATS19 specification. Its codes differ from the historic field; use the DfT guide. |
| `junction_control` | `int64` | Junction control code, including traffic signals, stop signs, and give-way/uncontrolled junctions; see the DfT guide for labels and unknown codes. |
| `second_road_class` | `int64` | Class of the second road at a junction; includes a code for not being at/near a junction. See the DfT guide for labels. |
| `second_road_number` | `int64` | Number of the second road; `0` can indicate a C or unclassified road without an official number, and `-1` indicates unknown. |

## Pedestrian crossing, conditions, and hazards

| Source field | Inferred type | Definition and coding notes |
|---|---|---|
| `pedestrian_crossing_human_control_historic` | `int64` | Historic human crossing-control code from the 2011 STATS19 specification or earlier. |
| `pedestrian_crossing_physical_facilities_historic` | `int64` | Historic physical pedestrian-crossing facility code from the 2011 STATS19 specification or earlier. |
| `pedestrian_crossing` | `int64` | Combined crossing type under the 2024 specification, including human controls and physical facilities; see the DfT guide for code labels. |
| `light_conditions` | `int64` | Lighting code: 1 daylight, 4 darkness with lights lit, 5 darkness with lights unlit, 6 darkness with no lighting, 7 darkness with lighting unknown. |
| `weather_conditions` | `int64` | Weather code covering fine, rain, snow, high winds, fog/mist, other, and unknown conditions; see the DfT guide for individual labels. |
| `road_surface_conditions` | `int64` | Road-surface code covering dry, wet/damp, snow, frost/ice, flood, oil/diesel, mud, and unknown; see the DfT guide. |
| `special_conditions_at_site` | `int64` | Special site-condition code, such as defective signals or markings, roadworks, or a defective surface; see the DfT guide. |
| `carriageway_hazards_historic` | `int64` | Carriageway hazard code under the 2011 STATS19 specification or earlier; retained as a historic coded field. |
| `carriageway_hazards` | `int64` | Carriageway hazard code under the 2024 specification, including objects, previous collisions, animals, and road-surface issues; see the DfT guide. |
| `urban_or_rural_area` | `int64` | Area code: 1 urban, 2 rural, 3 unallocated. |
| `did_police_officer_attend_scene_of_accident` | `int64` | Attendance code: 1 yes, 2 no, 3 self-completed report; see the DfT guide. |
| `trunk_road_flag` | `int64` | Trunk-road status: 1 trunk road, 2 non-trunk road. |

## Enhanced and adjusted severity fields

| Source field | Inferred type | Definition and coding notes |
|---|---|---|
| `enhanced_severity_collision` | `int64` | Source-provided enhanced collision-severity field. A code-label mapping was not present in the 2025 data guide reviewed; preserve the raw value and confirm its meaning before analysis. |
| `collision_injury_based` | `int64` | Reporting-basis flag: 0 based on severity reporting, 1 based on injury-code reporting. |
| `collision_adjusted_severity_serious` | `float64` | DfT model probability for a non-fatal collision to be serious under injury-based reporting. Sum this field to calculate adjusted serious totals; fatal collisions are not assigned an adjustment probability. |
| `collision_adjusted_severity_slight` | `float64` | DfT model probability for a non-fatal collision to be slight under injury-based reporting. Sum this field to calculate adjusted slight totals; fatal collisions are not assigned an adjustment probability. |

## Derived fields

The cleaned export adds the following fields to the 44 source fields:

| Derived field | Definition |
|---|---|
| `month` | Month number derived from `date`, from 1 to 12. |
| `month_name` | Month name derived from `date`. |
| `hour` | Hour of day derived from `time`, from 0 to 23. |
| `is_weekend` | Boolean indicating Sunday or Saturday using `day_of_week` codes 1 and 7. |
| `time_band` | Hour band: Night, Morning, Daytime, Afternoon, Evening, or Late evening. |
| `severity_label` | Readable label for `collision_severity`: Fatal, Serious, or Slight. |
| `urban_rural_label` | Readable label for `urban_or_rural_area`: Urban, Rural, Unallocated, or Unknown. |
| `light_condition_label` | Readable label for `light_conditions`, including unknown and lighting-unavailable categories. |
| `weather_condition_label` | Readable label for `weather_conditions`, including unknown and other categories. |
| `road_surface_condition_label` | Readable label for `road_surface_conditions`, including unknown categories. |

## Data conventions and profiling notes

- The 44 field names above match the supplied CSV exactly. The data types describe the raw pandas import; date and time are text in the source and should be parsed explicitly when cleaning.
- DfT category values are stored as codes rather than labels. Use the linked 2025 data guide, including its 2011-to-2024 conversion mapping, when interpreting codes.
- Source `-1` values do not uniformly mean a blank: the DfT guide often defines them as data missing or out of range, while meanings vary by field. Some fields also use `99` for unknown or self-reported unknown. Do not recode these without field-specific rules.
- The raw file has 8 explicit missing cells, all in the four coordinate fields across two collision records. No exact duplicate rows or repeated `collision_index` or `collision_ref_no` values were found.
- No derived fields are included in this dictionary; they should be documented when introduced in the cleaning or analysis notebooks.

