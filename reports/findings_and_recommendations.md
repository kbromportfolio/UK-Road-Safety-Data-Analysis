# UK Road Safety Data Analysis: Findings and Recommendations

## Executive summary

This report summarises 101,525 police-reported personal-injury collisions in Great Britain during 2025. The findings are descriptive and identify patterns for further investigation; they do not establish causation or estimate exposure-adjusted risk per journey.

- There were 1,453 fatal, 25,191 serious, and 74,881 slight collisions. Fatal and serious collisions together represented 26.24% of the records.
- Rural records had a higher fatal-or-serious share than urban records (30.88% versus 23.87%), while urban areas had more collisions overall (67,148 versus 34,373).
- Urban collisions involved 119,647 vehicles and 79,605 casualties; rural collisions involved 64,292 vehicles and 48,273 casualties. The rural averages per collision were higher for both vehicles and casualties.
- Friday had the highest collision count by weekday (16,811); Sunday had the lowest (11,197).
- November had the highest monthly collision count (9,188), and February the lowest (7,155).
- August had the highest monthly fatal-or-serious share (28.67%); January had the lowest (24.08%).
- Single-carriageway records were the most numerous (74,150) and had a 27.93% fatal-or-serious share.
- Among the available time bands, Night had the highest fatal-or-serious share (32.12%), though it also had far fewer collisions than Daytime.

These are proportions of recorded collisions, not exposure-adjusted rates. They should guide questions for further analysis, not be treated as evidence that a road type, time, or condition causes more risk.

## Scope and method

The analysis uses the Department for Transport's 2025 collision-level table and its cleaned export. Each row represents a collision, not an individual casualty. Severity is the source collision severity: fatal, serious, or slight. Counts and grouped percentages were calculated using the documented derived fields and source codes. The single-year dataset supports comparisons within 2025, not a multi-year trend.

The dataset contains 101,525 collision records, 183,948 vehicles involved, and 127,883 casualties. No rows were removed in cleaning. Two records with missing coordinates were retained for non-geographic analyses and are omitted from maps. Supporting aggregates are available in `reports/`; the reproducible analysis and visualisation steps are in `notebooks/03_data_analysis.ipynb` and `notebooks/04_data_visualisation.ipynb`.

## Findings

### Collision severity

| Collision severity | Collisions | Share |
|---|---:|---:|
| Fatal | 1,453 | 1.43% |
| Serious | 25,191 | 24.81% |
| Slight | 74,881 | 73.76% |
| **Total** | **101,525** | **100.00%** |

The 1,453 figure is fatal collisions, not the number of people killed. This file is collision-level and does not provide a casualty-level outcome breakdown.

### Differences between urban and rural records

Urban locations account for 67,148 collisions and rural locations for 34,373. Fatal or serious severity made up 23.87% of urban collisions and 30.88% of rural collisions, a difference of 7.01 percentage points. The rural share is higher in this dataset, but traffic volume, road use, reporting, and other exposure measures are not included. The difference is not a comparison of per-trip risk.

Four records are coded as unallocated. Their percentage is based on a very small count and should not be compared substantively with urban or rural results.

Urban records contained 119,647 vehicles and 79,605 casualties; rural records contained 64,292 vehicles and 48,273 casualties. Per collision, urban records averaged 1.782 vehicles and 1.186 casualties, while rural records averaged 1.870 vehicles and 1.404 casualties. Four unallocated records contained 9 vehicles and 5 casualties and are excluded from the urban/rural comparison. These are counts and averages among recorded collisions, not exposure-adjusted rates.

### Time patterns

Friday had the most collisions (16,811), while Sunday had the fewest (11,197). Sunday and Saturday had the highest fatal-or-serious shares by weekday, at 28.55% and 28.39%, respectively. Weekdays and weekends have different traffic patterns, and the dataset does not include exposure data to normalise for them.

November had the highest monthly count (9,188); February had the lowest (7,155). The fatal-or-serious share ranged from 24.08% in January to 28.67% in August. Monthly collision severity counts are shown below. One calendar year cannot establish a recurring seasonal pattern or a trend over time.

| Month | Collisions | Fatal | Serious | Slight | Fatal or serious |
|---|---:|---:|---:|---:|---:|
| January | 8,163 | 99 | 1,867 | 6,197 | 24.08% |
| February | 7,155 | 87 | 1,669 | 5,399 | 24.54% |
| March | 8,451 | 128 | 2,069 | 6,254 | 26.00% |
| April | 8,315 | 131 | 2,115 | 6,069 | 27.01% |
| May | 8,849 | 129 | 2,272 | 6,448 | 27.13% |
| June | 8,725 | 117 | 2,252 | 6,356 | 27.15% |
| July | 8,762 | 128 | 2,189 | 6,445 | 26.44% |
| August | 8,318 | 141 | 2,244 | 5,933 | 28.67% |
| September | 8,581 | 114 | 2,154 | 6,313 | 26.43% |
| October | 8,613 | 132 | 2,091 | 6,390 | 25.81% |
| November | 9,188 | 119 | 2,162 | 6,907 | 24.83% |
| December | 8,405 | 128 | 2,107 | 6,170 | 26.59% |

The Night band (00:00–05:59 under the cleaning notebook's time-band definition) had a fatal-or-serious share of 32.12% across 5,583 collisions. Daytime had the largest number of collisions (36,342) and a 25.94% fatal-or-serious share. These shares describe severity among recorded collisions in each band, not an individual's risk of travelling then.

### Road and environmental conditions

Among the recorded speed-limit categories, 60 mph locations had a fatal-or-serious share of 36.38% (4,623 of 12,709 collisions). By contrast, 30 mph locations had the highest volume (49,673 collisions) and a fatal-or-serious share of 24.81%. Speed-limit categories are not exposure-adjusted, and these descriptive comparisons do not show that the posted limit caused the severity difference.

Darkness with no street lighting had a fatal-or-serious share of 36.29% (2,062 of 5,682 collisions), compared with 25.33% in daylight (18,444 of 72,814). This pattern merits closer examination alongside road design, traffic exposure, and collision location.

For weather, fine conditions with high winds had a 32.17% fatal-or-serious share (230 of 715 collisions), closely followed by fog or mist (32.16%; 110 of 342). For road surface, flood conditions had a 32.45% share (49 of 151), and snow had 29.45% (43 of 146). These categories have comparatively small counts, so the percentages are less stable. Fine weather (83,405 collisions) and dry roads (75,679) had the greatest volumes; these high counts do not imply those conditions are more hazardous.

### Road layout

Single-carriageway records had the highest collision count (74,150) and the highest fatal-or-serious share among the documented road-layout categories (27.93%, or 20,707 collisions). Other layouts had lower within-category shares: dual carriageways 24.56% (3,588 of 14,610), one-way streets 20.56% (493 of 2,398), slip roads 20.01% (324 of 1,619), and roundabouts 19.47% (1,323 of 6,795). The unknown road-type category had a 10.70% share (209 of 1,953). These percentages compare severity among recorded collisions by road type; without traffic exposure they cannot establish that a road type is disproportionately risky.

The map displays collision locations but does not constitute a validated area-level hotspot analysis. Geographic disproportionality is therefore not established by this project.

## Recommendations

1. **Investigate rural and unlit-road patterns with exposure data.** Combine collision records with traffic volumes, road length, speed, lighting, and road-design information before prioritising locations or selecting interventions.
2. **Use location-specific evidence rather than raw urban counts.** Urban areas have more recorded collisions overall, but counts alone reflect neither travel exposure nor risk. Consider exposure-adjusted rates and local context when comparing areas.
3. **Examine night-time and weekend severity further.** Review collision locations, road characteristics, road-user types, and travel volumes to determine whether the observed severity shares persist after accounting for these factors.
4. **Avoid drawing seasonal conclusions from one year.** Add multiple comparable years, validate changes in definitions and reporting, and account for exposure before interpreting time trends.
5. **Improve linked data and code interpretation.** Obtain compatible vehicle- and casualty-level tables, documented mappings for outstanding fields, and validated geographic boundaries. This would support person-level outcomes and more reliable spatial and category analysis.

These recommendations describe next analytical steps, not proven interventions. Any operational or policy decision should use additional evidence and appropriate evaluation.

## Limitations

- The supplied data covers Great Britain, not all of the United Kingdom.
- Police-reported personal-injury collision records are not a complete record of all road incidents; unreported collisions are not represented.
- Only one year is analysed, so long-term trends and recurring seasonal patterns cannot be assessed.
- There are no traffic-volume, distance-travelled, population, or journey denominators. Raw counts and within-category percentages cannot measure exposure-adjusted risk.
- This is a collision-level table. A collision severity is not equivalent to a count of people killed or injured at that severity; casualty-level records were not supplied.
- Two collisions have missing coordinates. Precise geographic boundary validation and some high-cardinality code lookups remain pending; `enhanced_severity_collision` was not interpreted.
- Category relationships are descriptive. No causal inference or adjustment for confounding factors was performed.

## Supporting outputs

- `notebooks/03_data_analysis.ipynb` — descriptive analysis and grouped metrics.
- `notebooks/04_data_visualisation.ipynb` — chart generation.
- `reports/monthly_collision_metrics.csv`
- `reports/monthly_severity_metrics.csv`
- `reports/weekday_collision_metrics.csv`
- `reports/urban_rural_severity_metrics.csv`
- `reports/urban_rural_vehicle_casualty_metrics.csv`
- `reports/casualty_by_severity_metrics.csv`
- `reports/road_type_severity_metrics.csv`
- `reports/condition_severity_metrics.csv`
- `images/` — exported visualisations.