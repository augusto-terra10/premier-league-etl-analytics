# Data Model – Tableau

## 1. Overview

The data model was designed to support both match-level and team-level analysis of the 2023–2024 Premier League season.

The dataset was initially prepared in Alteryx at match level, with one record representing each fixture. Both home and away team information, including their respective scores, were stored within the same record.

After connecting the dataset to Tableau, a pivot transformation was applied to restructure the data into a team-oriented format.

This transformation generated two records per match, allowing individual team performance to be analysed while retaining the original match identifiers and fixture information.

## 2. Original Data Structure

The original dataset contained 380 records, representing the 380 matches played during the season.

Each record included information about both participating teams.

The main data attributes included:

| Data Attribute | Description |
|---|---|
| Match ID | Unique identifier for each match |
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
- One unique Match ID per fixture.
- Home and away team information stored in the same record.

**Original dataset: 380 rows representing 380 matches.**

## 3. Data Restructuring – Tableau Pivot

To support team-level analysis, a pivot transformation was performed in Tableau.

The transformation converted the original home and away team information into separate records.

Each match was represented by:

- One record for the home team.
- One record for the away team.

The resulting structure allowed team information to be analysed using a common team field rather than relying exclusively on separate home and away columns.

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

Following the pivot transformation, the dataset contained 760 records.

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

The final dataset supports two analytical levels:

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
