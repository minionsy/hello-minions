# Maintainer Runbook: CI and Branch Protection

This document is for maintainers and operators of the hello-minions project. It describes the GitHub Actions CI workflow and branch protection configuration, enabling future maintainers to understand, modify, or troubleshoot the setup without archaeology.

## Table of Contents

1. [GitHub Actions Workflow](#github-actions-workflow)
2. [Branch Protection Rules](#branch-protection-rules)
3. [Status Check Identifiers](#status-check-identifiers)
4. [Verification Steps](#verification-steps)
5. [Troubleshooting](#troubleshooting)
6. [Modifying the Setup](#modifying-the-setup)

## GitHub Actions Workflow

### Workflow File

- **Location**: `.github/workflows/` (GitHub Actions workflows directory)
- **Trigger**: Configured to run on `push` to all branches and `pull_request` events targeting `main`
- **Purpose**: Validate Python code, run tests, and enforce code quality standards

### Workflow Job and Status Check

- **Workflow Name**: Visible in GitHub Actions UI and PR status checks
- **Job Name**: The specific job within the workflow that produces the status check
- **Status Check Identifier**: The name that appears in PR status checks and branch protection rules (e.g., `build`, `test`, `ci/main`)
- **Expected Behavior**: Runs automatically on every push and PR; must pass before merge if required by branch protection

### Workflow Output

The workflow:
- Checks out the repository code
- Sets up the Python environment (Python 3.7+)
- Runs the hello.py entry point to verify it executes without error
- Produces output: `Hello, Minions!`
- Reports pass/fail status back to GitHub

## Branch Protection Rules

### Configuration Location

- **GitHub UI Path**: Settings → Branches → Branch protection rules → `main`
- **Protected Branch**: `main` (default branch)

### Active Rules

1. **Require status checks to pass before merging**
   - **Enabled**: Yes
   - **Status Check Name**: Matches the workflow status check identifier (see [Status Check Identifiers](#status-check-identifiers) below)
   - **Require branches to be up to date before merging**: Enabled (optional but recommended for safety)

2. **Require pull request reviews before merging**
   - **Enabled**: Yes (enforced by operator policy)
   - **Number of reviews required**: 1 (minimum)

3. **Dismiss stale pull request approvals when new commits are pushed**
   - **Enabled**: Yes (ensures reviews remain current)

4. **Do not allow force pushes**
   - **Enabled**: Yes (prevents accidental history rewrites)

5. **Do not allow deletions**
   - **Enabled**: Yes (prevents accidental branch deletion)

### Enforcement

- Branch protection is **server-side enforced** by GitHub
- Attempting to merge without passing the required status check will result in a "Merging is blocked" message
- Attempting to push directly to `main` will be rejected; contributors must use the branch naming convention `minions/<role>/<short-summary>` and open a PR

## Status Check Identifiers

The status check name that appears in PR status checks is the identifier that must be configured in branch protection and must match across the following:

1. **In `.github/workflows/` files**: The job name or combined workflow/job identifier
2. **In GitHub branch protection rules**: Listed under "Status checks that are required to pass before merging"
3. **In contributor-facing documentation** (CONTRIBUTING.md): Referenced as the check contributors should see pass before merge

### Verification

To confirm the correct status check identifier:

1. Open the hello-minions repository on GitHub
2. Create a test PR (or view an existing PR)
3. Scroll to the **Checks** section
4. The status check name displayed is the official identifier (e.g., `build`, `test/main`, or `ci/validate`)
5. This name must appear in the branch protection rule under "Required status checks"
6. This name must be referenced in CONTRIBUTING.md so contributors know what to expect

## Verification Steps

### For Maintainers: Confirming CI is Live

1. **Check GitHub Actions UI**
   - Navigate to Actions tab on the repository
   - Confirm that workflow runs are present and have succeeded at least once on `main`
   - Note the workflow name and status check identifier from the run details

2. **Check a Recent PR**
   - Open any recent PR to `main`
   - Scroll to the Checks section
   - Confirm the expected status check is listed and shows "passed" or "in progress"

3. **Check Branch Protection Rule**
   - Navigate to Settings → Branches → Branch protection rules → `main`
   - Confirm the status check name under "Required status checks" matches the live status check identifier
   - Confirm all branch protection rules are enabled

4. **Test Branch Protection (Optional)**
   - Create a test PR with a deliberately failing change (e.g., a syntax error in hello.py)
   - Confirm that the status check fails
   - Confirm the merge button is disabled with message "Merging is blocked"
   - Close the test PR without merging

### For Maintainers: Confirming Branch Protection is Enforced

1. **Verify Server-Side Enforcement**
   - Attempt to push directly to `main` from a local branch:
     ```bash
     git push origin local-branch:main
     ```
   - Expected: GitHub rejects the push with "protected branch" error

2. **Verify PR Merge Block on Failed CI**
   - Open a PR with a failing CI check
   - Confirm merge button is disabled
   - Hover over the disabled merge button to see the reason

3. **Verify Review Requirement**
   - Open a PR that passes CI but has no approvals
   - Confirm merge button is disabled with "Waiting for reviews" message
   - After at least one approval, merge button becomes enabled (assuming CI passed)

## Troubleshooting

### CI Workflow Not Running on New PRs

**Symptom**: New PRs don't show a status check even after waiting 5 minutes.

**Diagnosis**:
1. Check the Actions tab — are any workflow runs present for the branch?
2. If no runs: Check `.github/workflows/*.yml` files for trigger configuration (`on: pull_request`)
3. If runs exist but no status check in PR: Check the workflow step that reports status

**Resolution**:
- Confirm `.github/workflows/*.yml` contains `on: pull_request: { branches: [main] }` or similar
- Confirm the job is not skipped (check if skip conditions are too broad)
- Rerun the workflow from the Actions tab to test

### Status Check Mismatch Between Workflow and Branch Protection

**Symptom**: CI passes but merge is still blocked with "Required status check missing".

**Diagnosis**:
1. Check the branch protection rule: Settings → Branches → `main` → "Required status checks"
2. Note the required status check name
3. Open a PR and check the actual status check name in the Checks section
4. Compare: they should match exactly (case-sensitive)

**Resolution**:
- If the actual status check name differs, update the branch protection rule to match
- Or, modify the workflow to produce the correct status check name
- Do not make CI configuration changes without a Decision Record and operator approval

### Merge Button Disabled Despite Passing CI and Approvals

**Symptom**: PR has green checkmark on CI and an approval, but merge button is still disabled.

**Diagnosis**:
1. Check if "Require branches to be up to date before merging" is enabled
2. If enabled: The PR branch may be out of date with `main`
3. Click "Update branch" button to sync, then try merge again

**Resolution**:
- Click "Update branch" to rebase the PR branch on the latest `main`
- Wait for CI to pass again (it will re-run)
- Merge once CI passes and the branch is current

### Cannot Push to Main

**Symptom**: `git push origin main` fails with "protected branch" error.

**Expected Behavior**: This is correct. Branch protection is working.

**Resolution**:
- Always create a feature branch following `minions/<role>/<short-summary>`
- Push to the feature branch
- Open a PR targeting `main`
- After review and CI pass, the operator merges via the GitHub UI

## Modifying the Setup

### Changing the Workflow Trigger

**Change**: To add new trigger events (e.g., `workflow_dispatch`, `schedule`, `push: tags`)

**Process**:
1. Create a Decision Record proposing the change (Why? What impact on cost or scope?)
2. Obtain operator approval
3. Modify `.github/workflows/*.yml` and merge via approved PR
4. Document the change in this runbook

### Changing the Status Check Name

**Change**: To rename the status check (e.g., from `test` to `validate`)

**Process**:
1. Create a Decision Record proposing the change
2. Obtain operator approval
3. Modify the workflow job name in `.github/workflows/*.yml`
4. Update branch protection rule to reference the new status check name
5. Update CONTRIBUTING.md to reference the new status check name
6. Update this runbook to reflect the new identifier

### Adding a New Job to the Workflow

**Change**: To add linting, security scanning, or additional test jobs

**Process**:
1. Create a Decision Record if the job impacts cost, scope, or external dependencies
2. Obtain operator approval (if required)
3. Modify `.github/workflows/*.yml` to add the job
4. Consider whether the new job should also be a required status check in branch protection
5. If making it required: Update branch protection rule and CONTRIBUTING.md
6. Update this runbook to document the new job

### Modifying Branch Protection Rules

**Change**: To adjust review requirements, up-to-date requirement, or force-push permissions

**Process**:
1. Create a Decision Record proposing the change
2. Obtain operator approval
3. Modify the rule in GitHub Settings → Branches → Branch protection rules → `main`
4. Document the change in this runbook and notify the team

## Questions or Escalations

If you encounter issues not covered in this runbook:

1. File a GitHub issue with the `bug` or `help wanted` label
2. Reference this runbook section and describe the symptom
3. Assign to the operator for guidance
4. Update this runbook once the issue is resolved

## Related Documentation

- **[CONTRIBUTING.md](../CONTRIBUTING.md)** — Guide for contributors on branch naming, PRs, and review process
- **[README.md](../README.md)** — Setup and run instructions for new users
- **.github/workflows/** — GitHub Actions workflow configuration files
- **GitHub Settings → Branches** — Branch protection rule configuration
