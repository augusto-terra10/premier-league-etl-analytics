# Data Model – Tableau

## 1. Overview

The data model is designed to support both match-level and team-level analysis for the Premier League season selected by the user in the Alteryx Analytic App.

The dataset is initially prepared in Alteryx at match level, with one record representing each fixture. Both home and away team information, including their respective scores, are stored within the same record.

The record counts shown in this document refer to the 2023–2024 example. Other selected seasons may have different numbers of matches and records.

After connecting the dataset to Tableau, a pivot transformation was applied to restructure the data into a team-oriented format.

This transformation generated two records per match, allowing individual team performance to be analysed while retaining the original match identifiers and fixture information.

## 2. Original Data Structure

For the 2023–2024 example, the original dataset contained 380 records, representing the 380 matches played during that season.

Each record included information about both participating teams.

| Data Attribute | Description |
|---|---|
| Match ID | Match identifier |
| Fixture ID | Fixture identifier returned by the API |
| Matchweek | Matchweek in which the fixture was played |
| Home Team | Name of the home team |
| Away Team | Name of the away team |
| Goals Home | Goals scored by the home team |
| Goals Away | Goals scored by the away team |
| Half-time Score | Home and away scores at half-time |
| Match Result | Final match outcome |

### Original Data Grain

The original dataset had a match-level grain:

- One row per match.
- One Match ID per fixture.
- Home and away team information stored in the same record.

**2023–2024 example: 380 rows representing 380 matches.**

## 3. Data Restructuring – Tableau Pivot

To support team-level analysis, a pivot transformation was performed in Tableau.

The transformation converted the original home and away team information into separate records.

Each match was represented by:

- One record for the home team.
- One record for the away team.

### Example of the Transformation

**Before Pivot – Match-Level Structure**

| Match ID | Home Team | Away Team | Goals Home | Goals Away |
|---|---|---|---:|---:|
| 1001 | Team A | Team B | 2 | 1 |
| 1002 | Team C | Team D | 0 | 0 |

**After Pivot – Team-Level Structure**

| Match ID | Team | Team Site | Goals Home | Goals Away |
|---|---|---|---:|---:|
| 1001 | Team A | Home | 2 | 1 |
| 1001 | Team B | Away | 2 | 1 |
| 1002 | Team C | Home | 0 | 0 |
| 1002 | Team D | Away | 0 | 0 |

*Note: The example uses illustrative team names and simplified Team Site labels.*

## 4. Final Data Structure

For the 2023–2024 example, the pivot transformation produced 760 records. The number of records will depend on the number of matches in the selected season.

| Metric | Original Dataset | After Pivot |
|---|---:|---:|
| Matches | 380 | 380 |
| Records | 380 | 760 |
| Records per Match | 1 | 2 |
| Home Team Record | Included | Separate row |
| Away Team Record | Included | Separate row |

The final dataset retained the original Match ID, allowing both records associated with the same fixture to be identified.

## 5. Data Granularity

Understanding data granularity was important when developing the Tableau calculations and dashboard.

The final dataset supports two analytical levels.

### Team-Level Analysis

Each row represents one team participating in a match.

This structure allows the analysis of:

- Team wins, losses, and draws.
- Individual team performance.
- Home and away performance.
- Team-specific match results.
- League standings.

### Match-Level Analysis

Although the dataset contains two records per match, each fixture must be counted only once when performing match-level analysis.

For this reason, distinct counting was used in Tableau calculations.

**Example:**

```tableau
COUNTD([Match ID])
```

This ensures that each match is counted once, even though it appears in two records.

## 6. Aggregation Considerations

The two-row structure requires different aggregation approaches depending on the analytical objective.

| Analysis Type | Recommended Approach |
|---|---|
| Number of Matches | COUNTD(Match ID) |
| Number of Teams | COUNTD(Team) |
| Team-Level Results | Team-specific result classification |
| Match Scoreline Frequency | COUNTD(Match ID) |
| Match-Level Outcomes | COUNTD(Match ID) |

Using distinct match identifiers prevents duplicated fixture records from inflating match-level metrics.

## 7. Data Model Benefits

The pivot transformation provided several analytical benefits:

- Enabled team-level analysis using a common team dimension.
- Simplified comparisons between home and away team performance.
- Supported team selection and filtering in the dashboard.
- Preserved match identifiers for fixture-level analysis.
- Allowed team-level and match-level metrics to coexist within the same dataset.

## 8. Summary

The data modelling process transformed the original match-level dataset into a team-oriented structure while preserving the identifiers required for match-level analysis.

The final structure contained 760 records representing 380 unique matches, with two records per fixture.

Understanding this data structure was essential for developing accurate Tableau calculations, avoiding double-counting, and supporting interactive team and match analysis.

---

*The data model demonstrates the importance of data granularity and appropriate aggregation when transforming match-level data into a structure suitable for team performance analysis.*
