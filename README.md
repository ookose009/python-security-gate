# python-security-gate

A reusable GitHub Actions workflow that runs security checks on Python projects:

- **pip-audit** — scans dependencies for known CVEs
- **Bandit** — static analysis for common Python security issues
- **gitleaks** — scans for leaked secrets in commit history

## Usage

In the calling repo, add `.github/workflows/security.yml`:

```yaml
name: Security Checks

on:
  push:
    branches: [ main ]

jobs:
  call-security-pipeline:
    uses: YOUR_USERNAME/python-security-gate/.github/workflows/reusable-security.yml@main
```

That's the entire file needed — the actual scanning logic lives here and runs remotely.

### Optional inputs

| Input | Default | Description |
|---|---|---|
| `python-version` | `'3.11'` | Python version to install before scanning |
| `working-directory` | `'.'` | Folder containing `requirements.txt` or `pyproject.toml`, for repos where Python code isn't at the root |

Example with both set:

```yaml
jobs:
  call-security-pipeline:
    uses: YOUR_USERNAME/python-security-gate/.github/workflows/reusable-security.yml@main
    with:
      python-version: '3.12'
      working-directory: backend
```

## Requirements

- The calling repo must be a Python project.
- Dependencies should be declared via `requirements.txt` or `pyproject.toml` (Poetry). If neither is found, dependency install and `pip-audit` are skipped, but Bandit and gitleaks still run.
- Runs on `ubuntu-latest`. Fine for essentially any Python repo, since these are static scans, not execution.

## Reports

The Bandit report (`bandit-report.json`) is uploaded as a workflow artifact on every run, even if the scan fails, so you can download and review findings from the Actions tab.
