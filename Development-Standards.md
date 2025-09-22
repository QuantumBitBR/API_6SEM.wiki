## Commit Standards
### Objective
Ensure that commit messages are clear, descriptive, and follow a consistent format based on Conventional Commits.

### Example
```bash
QB-123-feat(login): adds authentication with Google
```

### Guidelines
- Always use lowercase letters.
- Follow the pattern `QB-{task-number}-{type}(scope): {message}`.
- Write commit messages in English.
- Acceptable commit types:
  - `feat`: New feature.
  - `fix`: Bug fix.
  - `test`: Test-related changes.
  - `refactor`: Code refactoring.
  - `chore`: Dependency or configuration changes.
  - `docs`: Documentation updates.
  - `ci`: CI configuration changes.
  - `misc`: Other types of changes.
  - `style`: Code style or formatting changes.
  - `hotfix`: Production fix.


### Branch Naming
Maintain a consistent pattern when creating branches.
```bash
QB-XX-description
```

### Pre-Commit

To ensure commit messages follow the correct pattern, we use the  [pre-commit](https://pre-commit.com/).

#### Requirements
To install the pre-commit, you need to have installed on your machine:
- Git
- Python
- Pip

#### Installation

1. Install the Pre-Commit with Pip
```bash
pip install pre-commit
```

2. Run the following command to activate the hooks defined in the .pre-commit-config.yaml file already present in the project root:
```bash
pre-commit install --hook-type commit-msg
```

### Guidelines
- **Main Branches**:
  - The main branches for the project are `main`, which holds the most up-to-date project delivery, and `sprint` branches, with one created for each sprint delivery. New PRs are opened into the sprint branch during the development process. Examples of sprint branches: `sprint-01`, `sprint-02`.
- **Feature Branches**:
  - Start with `feat-{task-number}-task-{name}` (e.g., `feat-123-create-login`).


---

## Code Review
### Objective
Ensure code quality through collaborative reviews and constructive feedback.

### Example
- **Pull Request**: "Fix email validation bug"
- **Checklist**:
  - [ ] Code works as expected.
  - [ ] Tests were added or updated.
  - [ ] Documentation was updated.

### Guidelines
- Create PRs with clear and detailed descriptions.
- Review code focusing on improvements and standards compliance.
- Provide constructive and objective feedback.
- Every PR must be reviewed and approved by at least one developer before merging.

---

## Definition of Done (DoD)
### Objective
Define the criteria that must be met to consider a task complete.

### Criteria
- ✅ Code developed and reviewed with an approved and commented PR.
- ✅ Functionality was tested and meets all defined acceptance criteria.
- ✅ Automated tests (if applicable) were created and passed successfully.
- ✅ The interface was validated according to design requirements.
- ✅ Documentation was updated (e.g., API, user manual, etc.).
- ✅ Code was integrated into the main repository without conflicts.
- ✅ Functionality was approved by the team or Product Owner.

---

## Definition of Ready (DoR)
### Objective
Define the criteria that must be met to consider a task ready to be worked on.

### Criteria
- ✅ Title and description of the history are comprehensible.
- ✅ The expected impact is described and validated with the PO.
- ✅ The user story is short enough to fit in a sprint.
- ✅ Mockups, flows, or technical documentation available (when necessary).
- ✅ Development/tests environments ready.
- ✅ Unit tests and acceptable criteria mapped.
- ✅ Effort estimation completed.

