# Premier League 2023–2024 | End-to-End Data Analytics Project

## Project Overview

This project explores the 2023–2024 English Premier League season through an end-to-end data analytics workflow, combining API integration, ETL development, data preparation, and interactive data visualisation.

Using a Football API as the data source, Alteryx Designer was used to retrieve, parse, clean, and transform match data into a structured dataset. The prepared data was then analysed in Tableau, where calculated fields, performance metrics, and interactive visualisations were developed to explore team performance, scoring patterns, and match outcomes throughout the season.

The project demonstrates the integration of data extraction, transformation, validation, and visualisation techniques to turn raw football data into meaningful insights.

## Project Objectives

The main objectives of this project were to:

- Integrate with a Football API to retrieve Premier League match data.
- Develop an Alteryx workflow to process and transform API responses.
- Prepare a structured dataset suitable for analytical reporting.
- Apply data quality checks to support data consistency and reliability.
- Develop calculated fields and analytical metrics in Tableau.
- Build an interactive dashboard to explore team performance and season trends.
- Identify patterns in scoring, match outcomes, and team performance.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Football API | Source of Premier League match data |
| Alteryx Designer | API integration, data extraction, parsing, and transformation |
| Tableau | Data analysis, calculated fields, and interactive dashboard development |
| GitHub | Project documentation and portfolio presentation |

## Project Workflow

The project follows an end-to-end analytics process:

**1. Data Extraction – Football API**

- Connect to the Football API.
- Retrieve match information for the 2023–2024 Premier League season.
- Extract relevant fixture and match statistics.

**2. Data Preparation – Alteryx Designer**

- Process and parse API responses.
- Select and organise relevant data fields.
- Clean and transform the extracted data.
- Prepare the final dataset for Tableau analysis.

**3. Data Restructuring – Tableau**

- Connect to the prepared dataset.
- Apply pivot transformations to restructure match data.
- Generate two records per match ID, representing the home and away teams.
- Retain match-level identifiers and information for fixture-level analysis.

**4. Data Analysis & Visualisation – Tableau**

- Connect to the prepared dataset.
- Develop calculated fields and analytical metrics.
- Create KPIs and performance visualisations.
- Implement interactive filters and dashboard actions.
- Explore match outcomes and team performance.

**5. Insights & Reporting**

- Analyse scoring trends throughout the season.
- Compare home and away performance.
- Explore league standings and team results.
- Investigate match outcomes based on half-time positions.

## Dataset Overview

The final dataset represents the 2023–2024 Premier League season.

| Metric | Value |
|---|---:|
| Season | 2023–2024 |
| Teams | 20 |
| Matchweeks | 38 |
| Total Matches | 380 |
| Dataset Records | 760 |

**Data Structure**

Each match is represented by two records in the final dataset: one for the home team and one for the away team.

Both records share the same match identifier and fixture-level information, including the home and away scores. This structure allows team-level analysis while retaining the ability to analyse each match as a single fixture.

Distinct match identifiers are used in Tableau aggregations to avoid double-counting fixtures.

## Tableau Dashboard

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
- **Top 10 Scorelines:** Identifies the most frequent match scorelines.
- **Goals per Match Distribution:** Analyses the distribution of total goals per fixture.
- **Final Result by Half-time Position:** Examines how half-time positions relate to full-time outcomes.

### Interactive Features

- Team selection through the league table.
- Match-week selection through the goals trend chart.
- Dynamic filtering of scoreline analysis.
- Interactive dashboard elements to explore season performance.

## Technical Skills Demonstrated

**Data Integration & ETL**
- API integration and data extraction.
- JSON data processing and parsing.
- Data cleaning and transformation.
- Workflow development using Alteryx Designer.

**Data Analysis & Visualisation**
- Tableau calculated fields.
- Aggregations and distinct counting.
- KPI development.
- Interactive dashboards and filter actions.
- Match and team performance analysis.

**Data Quality**
- Data consistency and validation.
- Record-level and match-level analysis.
- Handling duplicated fixture information across team records.

## Repository Structure

```text
premier-league-analytics/
│
├── README.md
│
├── alteryx/
│   ├── workflow.yxmd
│   └── screenshots/
│
├── tableau/
│   ├── dashboard.twbx
│   └── screenshots/
│
└── documentation/
    ├── project-overview.md
    ├── data-extraction.md
    ├── data-transformation.md
    ├── data-model.md
    ├── data-quality-validation.md
    ├── tableau-calculations.md
    └── dashboard-features.md
```

## Project Documentation

Detailed documentation covering the individual stages of the project will be available in the `documentation` folder.

## Author

**Augusto Terra**

Data Analytics | Business Intelligence | Data Visualisation

[GitHub Portfolio](https://github.com/augusto-terra10)
