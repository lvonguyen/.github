# .github Repository

This is the organization-wide GitHub configuration repository. Files here are inherited by all repositories in the organization that don't have their own versions.

## Contents

### `.github/`

| File | Description |
|------|-------------|
| `ISSUE_TEMPLATE/` | Issue templates for bug reports and feature requests |
| `PULL_REQUEST_TEMPLATE.md` | Default PR template |
| `CODEOWNERS` | Default code owners |
| `dependabot.yml` | Dependabot configuration |
| `workflows/` | Reusable GitHub Actions workflows |

### `profile/`

| File | Description |
|------|-------------|
| `README.md` | Organization profile displayed on GitHub |

## Usage

### Using Reusable Workflows

Reference workflows from this repo in your project:

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  go-ci:
    uses: lvonguyen/.github/.github/workflows/reusable-go-ci.yml@main
    with:
      go-version: '1.22'

  security:
    uses: lvonguyen/.github/.github/workflows/reusable-security-scan.yml@main
```

### Override Organization Defaults

To override any file for a specific repository, simply create the same file in that repository's `.github/` directory.

## Files Inherited By Repositories

- Issue templates (if repo has none)
- PR template (if repo has none)
- CODEOWNERS (if repo has none)
- Dependabot config (merged with repo config)

## Setup

This repository should be named `.github` and be public for the templates to be inherited by other repositories.

```bash
# Rename on GitHub or clone and push
git clone git@github.com:lvonguyen/dotgithub.git .github
cd .github
git remote set-url origin git@github.com:lvonguyen/.github.git
git push -u origin main
```
