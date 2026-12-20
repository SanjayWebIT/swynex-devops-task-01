# Input Assumptions – Task 01

**Project:** Set Up Repository Workflow  
**Organization:** Swynex Technologies – DevOps Internship  
**Task:** 01  
**Input type:** Synthetic practice data

## 1. Input files

- `practice-data.csv`: Original practice dataset.
- `data-dictionary.csv`: Field names, examples and descriptions.
- `validation-template.csv`: Template for recording validation tests.

## 2. Dataset assumptions

- The dataset contains 24 records and 5 columns.
- The CSV header contains the required field names.
- `run_id` is a synthetic identifier and must remain text.
- `stage` contains fictional workflow stages.
- `status` contains fictional status values.
- `duration_seconds` represents duration in seconds and should be a non-negative integer.
- `version` is a text field.

## 3. Data preservation

- Original input files will remain unchanged.
- Working output will be stored separately.
- Missing values will not be silently replaced.
- Invalid records will be reported rather than automatically corrected.

## 4. Validation assumptions

Three scenarios will be tested:

1. Normal input: valid CSV with all required columns and records.
2. Missing or empty input: empty CSV or missing required input.
3. Constraint violation: negative duration value.

## 5. Limitations

- All data is synthetic.
- The project does not connect to production systems.
- No real credentials or personal information are used.
- The validation rules are designed for this practice assignment.
