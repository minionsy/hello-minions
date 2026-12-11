# hello-minions

A tiny test project for trying Minions.

## Project Overview

hello-minions is a minimal test project designed to demonstrate and validate the Minions CI/CD and contribution workflow. It serves as a reference implementation for best practices in automated verification, branch protection, and contributor onboarding.

## Getting Started

### Prerequisites

- **Git**: Version control (any recent version)
- **Node.js**: Version 18 or later (for running and testing the project)
- **npm**: Included with Node.js
- **A text editor or IDE**: Any editor of your choice (VS Code, Vim, etc.)

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/minionsy/hello-minions.git
   cd hello-minions
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Verify the setup**
   ```bash
   cat README.md
   npm --version
   ```

## Building the Project

This is a minimal test project. **No build step is required**. The project is ready to run immediately after `npm install`.

If you need to compile or bundle code in the future, build instructions will be added here.

## Running Tests

Run the automated test suite:

```bash
npm test
```

This command executes all tests and is used by the CI pipeline to verify every pull request. Ensure tests pass locally before opening a PR.

## Contributing

Interested in contributing? Please follow the contribution workflow documented in [CONTRIBUTING.md](CONTRIBUTING.md).

Key points:
- Create a feature branch using the pattern `minions/<role>/<short-summary>`
- Keep commits focused with clear, conventional commit messages
- Push your branch and open a PR targeting `main`
- Expect automated CI checks and peer review before merge
- Do NOT merge your own work — the operator handles final approval and merge

## Questions?

If you have questions or run into issues, feel free to:
- Open a GitHub issue
- Check [CONTRIBUTING.md](CONTRIBUTING.md) for the full PR workflow
- Refer to the team runbook for configuration and troubleshooting details

Happy contributing!
