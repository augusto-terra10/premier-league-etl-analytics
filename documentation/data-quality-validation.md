# Data Quality & Validation

## 1. Overview

Data quality and validation were important components of the Premier League analytics project.

As the match data was retrieved from an external Football API, a validation process was incorporated into the Alteryx workflow to assess the completeness, consistency, and reliability of the extracted information before generating the final dataset.

Six validation checks were implemented within the Alteryx workflow. The validation output reported an expected value, an error count, and a PASS or FAIL status for each check.

All six validation checks returned PASS, with zero errors identified.

## 2. Alteryx Data Validation

The validation process was integrated directly into the Alteryx workflow, allowing the extracted data to be assessed before proceeding with the final output generation.

The validation output contained the following results:

| Validation Check | Expected | Error Count | Status |
|---|---:|---:|---|
| Missing Records Validation | 0 | 0 | PASS |
| Missing Fields Validation | 0 | 0 | PASS |
| Result Validation | 0 | 0 | PASS |
| Home Team games | 0 | 0 | PASS |
| Away Team games | 0 | 0 | PASS |
| Duplicates | 0 | 0 | PASS |

### 2.1 Validation Results

The validation output reported:

- **Missing Records Validation:** zero errors.
- **Missing Fields Validation:** zero errors.
- **Result Validation:** zero errors.
- **Home Team games:** zero errors.
- **Away Team games:** zero errors.
- **Duplicates:** zero errors.

### 2.2 Validation Summary

| Metric | Result |
|---|---:|
| Total Validation Checks | 6 |
| Successful Checks | 6 |
| Failed Checks | 0 |
| Total Errors | 0 |
| Overall Status | PASS |

All validation checks returned a PASS status.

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

These figures describe the dataset used in the subsequent analysis.

## 4. Tableau Data Structure Considerations

After connecting the prepared dataset to Tableau, a pivot transformation was applied to generate separate records for home and away teams.

This operation changed the dataset from 380 match-level records to 760 team-level records.

| Aspect | Consideration |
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
```

This ensures that each match is counted only once when analysing match-level metrics.

The distinction between team-level and match-level calculations was important when developing KPIs, scoreline analysis, and match outcome visualisations.

## 6. Data Quality Considerations

The project incorporated the following validation and modelling considerations:

- Missing record validation.
- Missing field validation.
- Match result validation.
- Home team game validation.
- Away team game validation.
- Duplicate validation.
- Consistency of match identifiers.
- Preservation of home and away team information.
- Appropriate aggregation to prevent double-counting.

## 7. Conclusion

Data validation was incorporated directly into the Alteryx ETL workflow to assess the quality of the extracted Football API data.

The six implemented validation checks all returned PASS, with zero errors identified.

Following this stage, the validated dataset was prepared for Tableau, where a pivot transformation generated two records per match to support team-level analysis.

Additional aggregation considerations were applied in Tableau to ensure that match-level metrics counted each fixture only once.

These validation and data modelling practices established a foundation for the project's analytical calculations and interactive dashboard.

---

*The validation process demonstrates the importance of incorporating data quality checks into ETL workflows to support accurate and reliable analytical reporting.*
