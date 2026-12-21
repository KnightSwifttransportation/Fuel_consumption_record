Dataset Validation Report

1. Dataset Overview

| Validation Metric | Result |
|---|---:|
| Total Records | 20,000 |
| Total Columns | 52 |
| Unique Trucks | 100 |
| Unique Drivers | 150 |
| Unique Routes | 380 |
| Unique Trip IDs | 20,000 |
| Date Range | November 1–30, 2026 |

2. Data Completeness

- Missing values: 0
- Duplicate complete records: 0
- Duplicate Trip IDs: 0
- All 52 columns contain 20,000 records.

3. Data Integrity Checks

The following checks were performed:

| Validation Check | Result |
|---|---|
| Trip ID uniqueness | Passed |
| Date format validation | Passed |
| Negative fuel consumption | No negative values found |
| Cargo exceeding maximum payload | No violations found |
| Odometer end below start | No violations found |
| Fuel cost calculation consistency | Passed |
| Fuel tank capacity limits | No violations found |
| Precipitation probability range | Passed |
| Positive trip durations | Passed |

4. Calculation Consistency

Fuel cost values are consistent with the following calculation:
Fuel Cost = Fuel Consumed × Diesel Price
Fuel efficiency values are consistent with planned trip distance:
Fuel Efficiency = (Fuel Consumed / Planned Distance) × 100
Fuel tank balance calculations show some differences that require further investigation.

5. Data Quality Observations

- All records contain complete information.
- Trip identifiers are unique.
- Multiple trucks, drivers, and routes are represented.
- Vehicle and operational measurements are available.
- Temperature values include negative readings, which may represent cold-weather conditions.
- Fuel tank balance consistency requires additional review.

6. Conclusion

The dataset contains 20,000 records and 52 features with no missing values or duplicate records.
Basic structural, numerical, and calculation consistency checks have been performed.
The dataset provides structured information for fuel consumption prediction, fuel cost analysis, anomaly detection, and fleet performance analysis.
Further validation of operational relationships is recommended before model development.
