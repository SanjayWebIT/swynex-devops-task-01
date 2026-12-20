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

text
swynex-devops-task-01/
├── data/
│   ├── original/
│   └── working/
├── tests/
│   └── validation-template.csv
├── docs/
│   └── workflow-diagram.md
├── scripts/
│   └── validate_csv.py
├── evidence/
├── INPUT-ASSUMPTIONS.md
├── README.md
└── .gitignore


### 4. Git Branch Workflow

The project uses three branches:

- `main` — protected release branch.
- `develop` — integration branch.
- `feature/csv-validation` — development of CSV validation.

Changes are developed in the feature branch and submitted through pull requests before reaching the release branch.

### 5. Data Handling

- Original practice data is stored separately in `data/original/`.
- Working copies are stored in `data/working/`.
- Original input files are preserved unchanged.
- Only synthetic practice data is used.
- No production systems, credentials, or personal information are used.

### 6. Validation Plan

The project covers three test scenarios:

| Test ID | Scenario | Expected result |
|---|---|---|
| T01 | Normal CSV input | Valid input accepted |
| T02 | Empty or missing input | Validation error reported |
| T03 | Negative duration value | Constraint violation reported |

Actual results and evidence will be recorded in `tests/validation-template.csv`.

### 7. Execution

CSV validation will be performed using the Python script:

powershell
python scripts/validate_csv.py


### 8. Project Status

- [x] Project folder and repository created
- [x] Original practice data added
- [x] Data dictionary added
- [x] Input assumptions documented
- [x] Git branches created
- [ ] CSV validation script completed
- [ ] Test results recorded
- [ ] Workflow diagram completed
- [ ] GitHub branch protection configured
- [ ] Final documentation and evidence completed

### 9. Learning Outcomes

- Git initialization and repository management
- Branch-based development
- GitHub remote repository configuration
- CSV data handling and validation
- Test documentation
- Pull request and release workflow

---

**Internship:** Swynex Technologies — DevOps Internship  
**Task:** Task 01 — Set Up Repository Workflow
