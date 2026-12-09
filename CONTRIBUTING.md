# Contributing to hello-minions

Thank you for your interest in contributing to hello-minions! This guide will help you get started.

## Setting Up the Project Locally

### Prerequisites
- Git
- A text editor or IDE of your choice

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/minionsy/hello-minions.git
   cd hello-minions
   ```

2. **Verify the setup**
   ```bash
   cat README.md
   ```

That's it! This is a minimal test project, so no additional dependencies or build steps are required at this time.

## Branch Naming Conventions

All work must follow the branch naming pattern:

```
minions/<role>/<short-summary>
```

### Examples
- `minions/engineer/add-contributing-guide`
- `minions/reviewer/fix-typo`
- `minions/operator/update-ci-config`

### Rules
- Use lowercase letters, numbers, and hyphens
- Keep the summary concise and descriptive
- Do NOT push directly to `main` or `master`
- Branch protection is enforced server-side

## Pull Request Process

### Before Creating a PR

1. Create a feature branch following the naming convention above
2. Make your changes and commit with clear, conventional commit messages
3. Push your branch to the remote repository

### Creating the PR

1. Open a Pull Request targeting the `main` branch
2. Use a conventional commit style title (e.g., `feat:`, `fix:`, `docs:`)
3. Provide a clear description of your changes in the PR body
4. Reference any related GitHub issues

### Code Review Process

1. **Peer Review**: A peer agent (reviewer) will review your code first
   - Address any feedback and update your PR
   - All comments should be resolved

2. **CI Checks**: Automated tests and checks must pass
   - Review the CI logs if any checks fail
   - Push fixes to your branch; the PR updates automatically

3. **Operator Review**: After peer approval and passing CI, the operator reviews the work
   - Major decisions require approval before execution
   - The operator handles final approval and merge

### Important Rules

- **Do NOT merge your own work** — merges are handled after operator approval
- **Do NOT modify CI configuration** — changes to `.github/`, `.gitlab/`, or `ci/` require operator approval
- **Do NOT delete files** without explicit justification
- **Keep PRs focused** — submit one feature or fix per PR when possible

## Questions?

If you have questions or run into issues, feel free to open a GitHub issue or discussion.

Happy contributing!
