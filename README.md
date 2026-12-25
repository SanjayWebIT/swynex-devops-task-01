# Swynex DevOps Internship — Task 01

## Project: CSV Validation and Git Repository Workflow

### 1. Project Overview

This project demonstrates a basic DevOps workflow using Git, GitHub, Python, and CSV validation.

The objective is to practice repository management, branch-based development, input validation, testing, and project documentation using synthetic practice data.

### 2. Tools and Technologies

- Git and GitHub
- Python
- Visual Studio Code
- PowerShell
- CSV files

### 3. Project Structure

```text
swynex-devops-task-01/
├── data/
│   ├── original/
│   │   ├── practice-data.csv
│   │   └── data-dictionary.csv
│   └── working/
│       └── working-output.csv
├── tests/
│   ├── validation-template.csv
│   ├── validation-results.csv
│   ├── empty-input.csv
│   └── invalid-input.csv
├── docs/
│   └── workflow-diagram.md
├── scripts/
│   └── validate_csv.py
├── evidence/
├── INPUT-ASSUMPTIONS.md
├── README.md
└── .gitignore


### 4. Git Branch Workflow

The project uses three main branches:

- `main` — release branch.
- `develop` — integration branch.
- `feature/csv-validation-implementation` — CSV validation implementation.

Development changes are committed to a feature branch and integrated through pull requests.

Workflow:

1. Develop changes in a feature branch.
2. Create a pull request into `develop`.
3. Review and merge the feature.
4. Create a pull request from `develop` into `main`.
5. Merge after review and checks.

The GitHub repository has a ruleset configured for the `main` branch.

### 5. Data Handling

- Original practice data is stored in `data/original/`.
- Working copies are stored in `data/working/`.
- Original input files are preserved unchanged.
- Only synthetic practice data is used.
- No production systems, credentials, or personal information are used.
- Invalid test data is maintained separately from the original dataset.

### 6. CSV Validation Implementation

A Python script is implemented at:

` scripts/validate_csv.py `

The validator checks:

- Required CSV column headers.
- Non-empty `run_id` values.
- Integer values in `duration_seconds`.
- Non-negative duration values.
- Missing and empty input files.

Invalid records are reported without automatically modifying the input.

### 7. Execution

Run the validator from the repository root using PowerShell:

powershell
python .\scripts\validate_csv.py


Expected successful output:

text
PASS: CSV validation successful.
Records validated: 24


### 8. Validation Test Results

Three test scenarios were executed.

| Test ID | Scenario | Expected Result | Actual Result |
|---|---|---|---|
| T01 | Normal CSV with 24 records | Accept valid input | PASS |
| T02 | Empty CSV file | Reject empty input | PASS |
| T03 | Negative duration (-10) | Reject invalid duration | PASS |

Exit codes:

- T01: `0` — successful validation.
- T02: `1` — expected rejection.
- T03: `1` — expected rejection.

Detailed results are recorded in:

`tests/validation-results.csv`

### 9. GitHub Repository Workflow

The implementation was integrated through GitHub pull requests.

- PR #1 — README documentation.
- PR #2 — CSV validation implementation merged into `main`.
- PR #3 — CSV validation implementation merged into `develop`.
- PR #4 — `develop` merged into `main`.

The final `main` and `develop` branches were verified to contain the same implementation.

### 10. Project Status

- [x] Project folder and Git repository created.
- [x] Original practice data added.
- [x] Data dictionary added.
- [x] Input assumptions documented.
- [x] Git branches created.
- [x] Python CSV validation script implemented.
- [x] Normal CSV validation tested.
- [x] Empty CSV validation tested.
- [x] Negative duration validation tested.
- [x] Test results recorded.
- [x] Workflow diagram completed.
- [x] GitHub branch ruleset configured.
- [x] Feature and release pull requests merged.
- [x] Final validation executed on `main`.

### 11. Learning Outcomes

Through this project, I practised:

- Git initialization and repository management.
- Feature-based branch development.
- GitHub remote repository configuration.
- Pull request and merge workflows.
- CSV data handling and Python validation.
- Positive and negative test scenarios.
- Validation result documentation.
- Repository documentation and release workflow.

---

**Internship:** Swynex Technologies — DevOps Internship  
**Task:** Task 01 — Set Up Repository Workflow  
**Repository:** https://github.com/SanjayWebIT/swynex-devops-task-01
