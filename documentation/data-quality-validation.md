# Data Quality & Validation

## 1. Overview

Data quality and validation were important components of the Premier League analytics project.

As the match data was retrieved from an external Football API, a validation process was incorporated into the Alteryx workflow to assess the completeness, consistency, and reliability of the extracted information before generating the final dataset.

Six validation checks were implemented within the Alteryx workflow. Each check compared the expected error count against the actual error count, providing a clear PASS or FAIL status.

All six validation checks were successfully passed, with zero errors identified.

## 2. Alteryx Data Validation

The validation process was integrated directly into the Alteryx workflow, allowing the extracted data to be assessed before proceeding with the final output generation.

The validation results included the following checks:

| Validation Check | Expected | Error Count | Status |
|---|---:|---:|---|
| Missing Records Validation | 0 | 0 | PASS |
| Missing Fields Validation | 0 | 0 | PASS |
| Result Validation | 0 | 0 | PASS |
| Home Team Games | 0 | 0 | PASS |
| Away Team Games | 0 | 0 | PASS |
| Duplicates | 0 | 0 | PASS |

### 2.1 Validation Results

The validation output confirmed:

- No missing records were identified.
- No missing fields were identified.
- No result validation errors were detected.
- No home team game validation errors were detected.
- No away team game validation errors were detected.
- No duplicate records were identified.

**Validation Summary**

| Metric | Result |
|---|---:|
| Total Validation Checks | 6 |
| Successful Checks | 6 |
| Failed Checks | 0 |
| Total Errors | 0 |
| Overall Status | PASS |

All validation checks returned a PASS status, confirming that the extracted dataset met the defined validation requirements.

## 3. Dataset Consistency

Following the validation process, the final Alteryx output contained one record per match, representing the original match-level structure.

The dataset covered the complete 2023–2024 Premier League season.

| Metric | Result |
|---|---:|
| Season | 2023–2024 |
| Teams | 20 |
| Matchweeks | 38 |
| Unique Matches | 380 |
| Records Before Tableau Pivot | 380 |

These figures provide a reference for understanding the structure and completeness of the dataset used in the subsequent analysis.

## 4. Tableau Data Structure Validation

After connecting the prepared dataset to Tableau, a pivot transformation was applied to generate separate records for home and away teams.

This operation changed the dataset from 380 match-level records to 760 team-level records.

The resulting structure required additional attention to aggregation levels when developing Tableau calculations.

| Validation Aspect | Consideration |
|---|---|
| Match Identification | Match ID retained across both team records |
| Record Structure | Two records generated per match |
| Match-Level Aggregation | Distinct match counting required |
| Team-Level Analysis | Team records used for individual performance analysis |
| Score Consistency | Home and away scores retained across both records |

## 5. Aggregation Accuracy

Because each match is represented by two records after the Tableau pivot, standard record counting could result in duplicated match totals.

To address this, distinct counting was used for fixture-level calculations.

For example:

```tableau
COUNTD([Match ID])
