# Dashboard Features

## Overview

The Tableau dashboard presents an analytical view of the 2023–2024 Premier League season. It combines season-level performance indicators, team standings, matchweek trends, and match-result analysis.

The dashboard uses the transformed dataset created in Tableau. The original Alteryx output contains 380 match records, while the Tableau pivot creates 760 team-level records by representing each match from both the home-team and away-team perspectives.

## Key Performance Indicators

The dashboard includes the following KPIs:

| KPI | Description |
|---|---|
| Matches | Number of distinct matches included in the analysis. |
| Teams | Number of teams represented in the season. |
| Total Goals | Total goals scored across the analysed matches. |
| Goals per Match | Average number of goals scored per match. |
| Clean Sheets | Number of clean-sheet occurrences represented in the analysis. |
| Highest Goals per Match | Highest total-goal count recorded in a single match. |
| Home Team Comeback Wins | Number of matches in which the home team won after trailing at half-time. |
| Home Team Comeback Losses | Number of matches in which the home team was leading at half-time but lost the match. |

## Visualisations

### Goals by Match Week

A line chart showing the goal-scoring trend across the 38 matchweeks. Users can select a matchweek to explore the results for that part of the season.

### League Table

A league table presenting team performance across the season. Selecting a team in the table filters the related dashboard analysis.

### Home vs Away Wins

A pie chart comparing the distribution of home-team wins and away-team wins.

### Top 10 Scorelines

A chart displaying the ten most frequent match scorelines. The ranking is based on the distinct match count for each scoreline.

The Top 10 is configured as a dimension-level Top filter on `Match Score`, ranked by `COUNTD([Match ID])`. This allows the chart to respond dynamically to the dashboard selections.

### Goals per Match Distribution

A chart showing how match goal totals are distributed across the season.

### Final Result by Half-time Position

A visualisation analysing full-time outcomes according to the score position at half-time. It distinguishes whether a team maintained a lead, lost a lead, completed a comeback, or whether the match remained or moved away from a draw.

## App and Dashboard Interactivity

The project includes two levels of user interaction:

### Alteryx Analytic App

- **Season selection:** Users select the Premier League season they want to explore. The selected season is passed into the Alteryx workflow and used for the data extraction.

## Dashboard Interactivity

The dashboard includes the following interactive features:

- **Team selection:** Selecting a team in the League Table filters the related dashboard views.
- **Matchweek selection:** Selecting a matchweek in the Goals by Match Week chart filters the analysis to the selected matchweek.
- **All other charts:** All charts update in response to the selected team or matchweek.

These interactions allow users to move from a season-wide overview to a more focused analysis of a team or matchweek.

## Analytical Use

The dashboard supports analysis of:

- Overall goal-scoring patterns throughout the season.
- Differences between home and away wins.
- The most common scorelines.
- The distribution of goals across matches.
- Team performance and league standings.
- How half-time positions relate to final match outcomes.
- Home-team comebacks and matches in which a half-time lead was lost.

## Tools

- **Tableau:** Data pivoting, calculated fields, visualisations, dashboard design, and interactive filtering.
- **Alteryx Designer:** Data extraction, preparation, transformation, and validation before the dataset is loaded into Tableau.
- **Football API:** Source of the Premier League fixture and match data used in the project.
