# Road Accident Data (RAD) — SQL Case Studies

A relational SQL case study analyzing road accident trends, severity, weather impact, vehicle types, and urban vs. rural distribution (`RAD_analysis` database).

## Files

| File | Description |
| :--- | :--- |
| `RAD_Case_studies.sql` | Database schema, sample dataset (Kensington & Chelsea, 2021), and analytical SQL queries |
| `Data_formate_of_RAD.xlsx` | Reference Excel data format for the road accident dataset |

## Database Schema

Normalized across 6 tables linked by `Accident_Index`:

- **`Accidents`** — Primary key `Accident_Index`, date, day of week, coordinates, casualties, vehicles, police force, speed limit, time
- **`Location`** — Junction control/detail, district, hazards, road surface, road type, urban/rural classification
- **`Accident_Severity`** — Severity level (`Serious`, `Slight`, etc.)
- **`Light_Conditions`** — Daylight / lighting condition categories
- **`Vehicle_Type`** — Involved vehicle classification
- **`Weather_Conditions`** — Weather condition categories

## Analytical Questions Covered

1. **Urban vs. Rural Distribution** — Accident counts and percentage share by area type
2. **Peak Accident Day** — Day of the week with the highest accident count
3. **Vehicle Type Breakdown** — Accident frequency per vehicle category
4. **Weather × Severity Analysis** — Join across `Weather_Conditions` and `Accident_Severity` (filtering for `Slight` severity)
5. **Total Accidents & Road Surface Conditions** — Aggregate totals and counts by dry/wet/icy surfaces

> **Note:** In the `Location` `INSERT` statement in `RAD_Case_studies.sql`, row `BS0000009` is missing a trailing comma before `BS0000010` — add it before executing the full script in one batch.

## Related Project

- **[road-accident-powerbi-dashboard](https://github.com/ShivangiM12/road-accident-powerbi-dashboard)** — Companion Power BI dashboard (`RAD.pbix`).

## Author

**Shivangi Mishra** — Senior Data Engineer
- Portfolio: [shivangim12.github.io](https://shivangim12.github.io)
- LinkedIn: [linkedin.com/in/ShivangiM15](https://linkedin.com/in/ShivangiM15)
- Email: shivangi96mishraspn@gmail.com
