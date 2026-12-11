# Alteryx – ETL Workflow

This folder contains the Alteryx workflow and Analytic App developed for the Premier League Analytics project.

The workflow allows users to select a Premier League season, retrieve the corresponding match data from the Football API, and process it into a structured dataset for Tableau analysis.

## Contents

- `API-Football workflow.yxwz` – Alteryx ETL workflow and Analytic App for season selection.
- `screenshots/` – Workflow screenshots and data validation results.

## Before Running the Workflow

The workflow uses the Football API (API-SPORTS) to retrieve Premier League fixture data.

**You must provide your own API key before running the workflow.**

1. Register for an API key at [API-SPORTS](https://www.api-sports.io/](https://www.api-football.com/).
2. Open the Alteryx workflow.
3. Locate the API request configuration used by the Download tool.
4. Replace the API key placeholder with your own API key in the `x-apisports-key` request header in the text tool.
5. Save the workflow and run the Analytic App.

**Important:** Never upload your personal API key to GitHub. Keep your credentials private and do not commit them in workflow files or screenshots.

## Workflow Execution

1. Open the Alteryx Analytic App.
2. Select the Premier League season you want to explore.
3. Run the app to execute the extraction and transformation workflow.
4. The workflow retrieves and processes the API response.
5. Data validation checks are performed.
6. The final dataset is exported as a CSV file for Tableau analysis.

## Documentation

For more details about the extraction, transformation, and validation processes, refer to:

- [Data Extraction](../documentation/data-extraction.md)
- [Data Transformation](../documentation/data-transformation.md)
- [Data Quality & Validation](../documentation/data-quality-validation.md)
