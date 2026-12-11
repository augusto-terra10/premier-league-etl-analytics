# Project Overview

## 1. Project Background

The English Premier League is one of the most competitive football leagues, generating a large volume of match data throughout each season. This data provides opportunities to analyse team performance, scoring patterns, match outcomes, and competitive trends.

This project is designed to let users explore different Premier League seasons through an Alteryx Analytic App. Users select the season they want to analyse, and the selected season is passed into the Alteryx workflow as an input for the Football API extraction.

An ETL workflow developed in Alteryx Designer retrieves, parses, cleans, and transforms the API response into a structured dataset. The prepared data is then connected to Tableau, where additional data restructuring, analytical calculations, and interactive visualisations are developed.

The documented example and validation results in this repository use the 2023–2024 Premier League season.

A pivot transformation was performed in Tableau to restructure the match-level dataset into a team-oriented format, generating two records per match ID: one representing the home team and another representing the away team.

This approach enabled both team-level and match-level analysis within the same dataset, supporting a comprehensive exploration of the Premier League season.

## 2. Business Context

Football match statistics provide valuable insights into team performance and competition trends.

However, raw match data needs to be extracted, structured, and transformed before it can be effectively analysed. This project addresses that process by combining API integration, ETL development, data restructuring, and interactive reporting.

The resulting dashboard enables users to investigate different aspects of the competition, including:

- Overall league performance and team standings.
- Home and away match performance.
- Scoring trends throughout the season.
- Frequency of different match scorelines.
- Match outcomes based on half-time positions.
- Team comebacks and changes in match outcomes.

## 3. Project Objectives

The main objectives of the project were to:

1. **API Integration:** Retrieve Premier League match data through a single extraction using an external Football API.
2. **ETL Development:** Build an Alteryx workflow to process and transform the API response.
3. **Data Preparation:** Clean, organise, and structure the extracted information for analytical use.
4. **Data Restructuring:** Apply pivot transformations in Tableau to generate separate records for home and away teams.
5. **Data Quality:** Validate data consistency and ensure accurate match-level and team-level aggregations.
6. **Data Analysis:** Develop calculated fields and analytical metrics in Tableau to evaluate match and team performance.
7. **Data Visualisation:** Build an interactive dashboard to communicate findings and support data exploration.

## 4. Project Scope

The solution is designed to support user-selected Premier League seasons. The 2023–2024 example documented here comprises 20 teams, 38 matchweeks, and 380 matches.

The project explores the following analytical areas:

| Analytical Area | Focus |
|---|---|
| League Performance | Team standings, wins, draws, losses, and goal difference |
| Scoring Trends | Total goals and goals scored throughout the season |
| Home vs Away Performance | Comparison of home wins, away wins, and draws |
| Scoreline Analysis | Most frequently occurring match scorelines |
| Goal Distribution | Distribution of total goals across matches |
| Half-time vs Full-time Outcomes | Relationship between half-time positions and final match results |
| Comeback Analysis | Matches in which teams recovered from a losing position |

## 5. Key Analytical Questions

The dashboard was designed to answer the following questions:

- Which teams performed best throughout the season?
- How did home and away results compare?
- How did scoring patterns change across matchweeks?
- What were the most frequently recorded scorelines?
- How were goals distributed across the 380 matches?
- How often did teams maintain a half-time lead, lose it, or recover from a losing position?
- How did match outcomes differ depending on the half-time position?

## 6. Project Workflow

The project follows an end-to-end data analytics process, from data extraction to interactive reporting.

### 6.1 Season Selection & Data Extraction – Alteryx Analytic App and Football API

- Allow the user to select the Premier League season through the Alteryx Analytic App.
- Pass the selected season into the Alteryx workflow as an input parameter.
- Use the selected season when requesting Premier League fixtures from the Football API.
- For the documented 2023–2024 example, retrieve the season's match dataset through a single API extraction, covering all 380 fixtures.

### 6.2 Data Preparation – Alteryx Designer

- Receive the selected season parameter from the Analytic App.
- Process and parse the API response.
- Select and organise relevant data fields.
- Clean and transform the extracted data.
- Prepare the output dataset for Tableau analysis.

### 6.3 Data Restructuring – Tableau

- Connect to the prepared dataset.
- Apply pivot transformations to restructure the match-level data.
- Generate two records per match ID, representing the home and away teams.
- Retain match-level identifiers and information to support fixture-level calculations.

### 6.4 Data Analysis & Visualisation – Tableau

- Develop calculated fields and analytical metrics.
- Create KPIs and performance visualisations.
- Implement interactive filters and dashboard actions.
- Analyse team performance, scoring patterns, and match outcomes.

### 6.5 Insights & Reporting

- Explore scoring trends throughout the season.
- Compare home and away performance.
- Analyse league standings and team results.
- Investigate match outcomes based on half-time positions.

## 7. Dataset Overview

The documented dataset represents the 2023–2024 Premier League season. Record counts and season statistics below are specific to this example and may differ for other selected seasons.

| Metric | Value |
|---|---:|
| Season | 2023–2024 |
| Teams | 20 |
| Matchweeks | 38 |
| Total Matches | 380 |
| Original Match Records | 380 |
| Records After Tableau Pivot | 760 |

### Data Structure

The original dataset contains one record per match, with information about both participating teams, their respective scores, and match results.

A pivot transformation in Tableau was used to convert this structure into two records per match:

- **Home Team Record:** Represents the home team participating in the fixture.
- **Away Team Record:** Represents the away team participating in the fixture.

Both records retain the same Match ID and match-level information, including home and away scores.

This structure supports team-level analysis while allowing individual fixtures to be counted only once when required.

Distinct match identifiers are used in Tableau aggregations to avoid double-counting fixtures in match-level calculations.

## 8. Tableau Dashboard

The dashboard provides an interactive overview of the Premier League season, focusing on league performance, scoring trends, and match analysis.

### Key Performance Indicators

- Total Matches
- Total Teams
- Total Goals
- Goals per Match
- Clean Sheets
- Highest Goals per Match
- Home Team Comeback Wins
- Home Team Comeback Losses

### Visualisations & Analysis

- **Goals by Match Week:** Tracks scoring trends throughout the season.
- **League Table:** Presents team standings and performance metrics.
- **Home vs Away Wins:** Compares home wins, away wins, and draws.
- **Top 10 Scorelines:** Identifies the ten most frequent match scorelines.
- **Goals per Match Distribution:** Analyses the distribution of total goals per fixture.
- **Final Result by Half-time Position:** Examines how half-time positions relate to full-time outcomes.

### Interactive Features

- Team selection through the league table.
- Matchweek selection through the goals trend chart.
- Dynamic filtering of scoreline analysis.
- Interactive dashboard elements to explore season performance.

## 9. Project Deliverables

The project consists of three main components:

**Alteryx – Data Extraction and Transformation**

An Alteryx Analytic App and ETL workflow allowing users to select a Premier League season, then retrieve, process, and prepare its match data through the Football API.

**Tableau – Data Restructuring, Analysis and Visualisation**

A Tableau solution incorporating pivot transformations, calculated fields, performance metrics, and an interactive dashboard.

**Technical Documentation**

Supporting documentation describing the API integration, data preparation process, dataset structure, validation approach, Tableau calculations, and dashboard functionality.

## 10. Tools & Technologies

| Technology | Application |
|---|---|
| Football API | Source of Premier League match data |
| Alteryx Designer | API integration and ETL development |
| Tableau | Data restructuring, analysis, and dashboard development |
| GitHub | Version control and project documentation |

---

*This project demonstrates an end-to-end approach to data analytics, combining API integration, ETL development, data preparation, data restructuring, analytical modelling, and interactive visualisation.*
