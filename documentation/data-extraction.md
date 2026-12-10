# Data Extraction – Football API Integration

## 1. Overview

The data extraction stage retrieves match information for the 2023–2024 English Premier League season using the API-SPORTS Football API.

The integration was developed in Alteryx Designer, allowing the API request to be configured dynamically and the response to be retrieved in a single extraction.

The API response contains fixture-level information, including match identifiers, teams, scores, match dates, and other relevant match statistics.

## 2. API Source

**Provider:** API-SPORTS – Football API

**Endpoint:**

https://v3.football.api-sports.io/fixtures

**Request Parameters:**

| Parameter | Value | Description |
|---|---|---|
| league | 39 | English Premier League |
| season | 2023 | 2023–2024 season |

**Request URL:**

https://v3.football.api-sports.io/fixtures?league=39&season=2023

The API uses the season's starting year as the season parameter.

## 3. API Authentication

The API request requires an API key for authentication.

The key is configured in the request header rather than being included in the URL.

This approach keeps the authentication credential separate from the request parameters.

**Header:**

- `x-apisports-key`: API authentication key

*Note: The API key is excluded from the GitHub repository for security reasons.*

## 4. Alteryx API Integration

The API connection was implemented using Alteryx Designer.

The workflow uses a dynamic URL construction approach, allowing the league and season parameters to be managed independently.

### 4.1 Input Configuration

A Text Input tool was used to define the API parameters.

| Field | Value |
|---|---:|
| League_ID | 39 |
| Season | 2023 |

### 4.2 Dynamic URL Construction

A Formula tool was used to construct the API endpoint dynamically.

**Calculated Field: `API_URL`**

```alteryx
"https://v3.football.api-sports.io/fixtures?league="
+ ToString([League_ID])
+ "&season="
+ ToString([Season])
