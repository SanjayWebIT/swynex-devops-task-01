
# Git Branch Workflow

## Branch Strategy

- `main`: Protected release branch.
- `develop`: Integration and testing branch.
- `feature/csv-validation`: Feature development branch.

## Workflow Diagram

mermaid
flowchart TD
    A[Start Task] --> B[Create Feature Branch]
    B --> C[Develop CSV Validator]
    C --> D[Run Validation Tests]
    D --> E{All Tests Pass?}
    E -->|No| C
    E -->|Yes| F[Push Feature Branch]
    F --> G[Pull Request: Feature to Develop]
    G --> H[Review and Merge]
    H --> I[Pull Request: Develop to Main]
    I --> J[Review and Approval]
    J --> K[Protected Main Branch]
    K --> L[Release]


## Branch Protection

The `main` branch is intended to be protected.

Changes should enter `main` through a pull request rather than direct pushes. Force pushes and branch deletion should be restricted.

## Validation Before Release

1. Verify CSV headers.
2. Verify required record fields.
3. Verify duration values are non-negative integers.
4. Run normal, empty-file, and negative-duration tests.
5. Review validation evidence before merging.
