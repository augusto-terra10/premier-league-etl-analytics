# Tableau Calculations

## 1. Overview

Tableau calculated fields were used to derive match-level and team-level metrics for the 2023–2024 Premier League analysis.

Because the dataset was pivoted to contain two records per match ID—one for the home team and one for the away team—the calculations need to account for the level of detail being analysed.

The examples below document calculations developed during the project. Field names and source values reflect the Tableau workbook discussed during development.

## 2. Match-Level Calculations

Match-level calculations describe the fixture as a whole. Since both team records retain the same match information, these calculations return the same result for both rows belonging to a match.

### 2.1 Match Score

Combines the home and away goals into a single scoreline.

```tableau
STR([Goals Home]) + "-" + STR([Goals Away])
```

**Example output:** `2-1`

This field is used to group matches by their final scoreline in the Top 10 Scorelines visualisation.

### 2.2 Half-Time Position

Identifies which side was leading at half-time, or whether the match was level.

```tableau
IF [Score Halftime Home] > [Score Halftime Away] THEN
    "Home Leading"
ELSEIF [Score Halftime Home] < [Score Halftime Away] THEN
    "Away Leading"
ELSE
    "Drawing"
END
```

The calculation classifies each fixture into one of three half-time positions:

- Home Leading
- Away Leading
- Drawing

## 3. Aggregation and Distinct Counting

The Tableau dataset contains two records per match after the pivot. For match-level metrics, counting rows would count each fixture twice.

Distinct counting is therefore used to count each match once.

### 3.1 Distinct Match Count

```tableau
COUNTD([Match ID])
```

This calculation counts unique matches, even though each match appears in two team records.

It was used in match-level analysis, including the Top 10 Scorelines visualisation.

### 3.2 Top 10 Scorelines

The Top 10 Scorelines worksheet uses:

- `Match Score` as the scoreline dimension.
- `COUNTD([Match ID])` as the measure.
- A Top 10 filter applied to `Match Score`, ranked by `COUNTD([Match ID])`.

This setup counts each fixture once and allows the Top 10 scorelines to update when a dashboard filter, such as matchweek or team selection, is applied.

## 4. Fixed Level of Detail (LOD)

A FIXED Level of Detail expression was created to identify the highest total goals scored in an individual fixture.

### 4.1 Biggest Score – Goals

```tableau
{ FIXED [Fixture ID] : MAX([Total Goals]) }
```

This calculation evaluates the maximum `[Total Goals]` value for each fixture, using `[Fixture ID]` as the fixed level of detail.

It supports the identification of the highest-scoring match or matches in the season.

## 5. Calculation Design Considerations

The calculations were developed with the pivoted data structure in mind.

| Requirement | Calculation Approach |
|---|---|
| Display a match scoreline | Combine home and away goals as text |
| Identify the half-time leader | Compare home and away half-time scores |
| Classify the match outcome | Combine half-time position and source match result |
| Classify a team's result | Interpret the source result using Team Site |
| Count matches once | `COUNTD([Match ID])` |
| Identify the highest goals per fixture | FIXED LOD using `[Fixture ID]` |

The distinction between fixture-level and team-level logic is essential. Fixture-level calculations describe the match as a whole, while team-level calculations interpret the outcome from the perspective of the team on each row.

## 6. Summary

Tableau calculated fields were used to transform raw match attributes into analytical categories and metrics.

The calculations supported scoreline analysis, half-time and full-time outcome analysis, team-specific results, distinct match counting, and highest-scoring fixture analysis.

Together, these calculations formed part of the analytical foundation for the Premier League dashboard.

---

*The calculations demonstrate the use of conditional logic, string functions, distinct aggregation, and Level of Detail expressions in Tableau.*
