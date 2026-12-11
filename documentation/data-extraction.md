# Data Extraction – Football API Integration

## 1. Overview

The project uses an Alteryx Analytic App to let users choose which Premier League season they want to explore.

The season selected by the user is passed into the Alteryx workflow and used as a parameter in the Football API request. This makes the extraction reusable across seasons instead of hard-coding the workflow to the 2023–2024 season.

The documented example in this repository uses the 2023–2024 Premier League season.

## 2. Season Selection – Alteryx Analytic App

The Alteryx Analytic App provides a season-selection input.

The selected value is used by the workflow as the season parameter for the API request. The extraction follows this general sequence:

1. The user opens the Alteryx Analytic App.
2. The user selects the Premier League season to analyse.
3. The selected season is passed into the Alteryx workflow.
4. The workflow uses that value when constructing the Football API request.
5. The API response is passed to the data preparation and validation steps.

## 3. API Endpoint

The project uses the Football API fixtures endpoint:

```text
https://v3.football.api-sports.io/fixtures
```

The request uses the following parameters:

| Parameter | Value / Purpose |
|---|---|
| `league` | `39` – Premier League |
| `season` | The season selected by the user in the Analytic App |

The API request uses the `x-apisports-key` header for authentication.

## 4. Dynamic API URL

The API URL is constructed dynamically in Alteryx using the selected league and season values.

The Formula tool expression used to build the URL is:

```alteryx
"https://v3.football.api-sports.io/fixtures?league="
+ ToString([League_ID])
+ "&season="
+ ToString([Season])
```

The resulting `API_URL` field is then used by the Download tool to make the request.

## 5. Extraction Output

For the documented 2023–2024 season example:

- Premier League league ID: `39`
- Season parameter: `2023`
- Matches retrieved: `380`
- Extraction approach: one API extraction for the selected season

The number of fixtures is season-dependent; 380 is the count for the documented 2023–2024 example, not a fixed assumption for every season.

## 6. Handover to Data Preparation

After the API response is retrieved, it is passed to the Alteryx data preparation workflow for parsing, field selection, cleaning, transformation, and validation.

The resulting structured dataset is then prepared for use in Tableau.

## 7. Summary

The Alteryx Analytic App makes the extraction season-selectable. By passing the user's season selection into the API request, the same workflow can be used to retrieve Premier League fixture data for different seasons.

---

*This document describes the season-selection and API extraction stage of the Premier League analytics project.*
