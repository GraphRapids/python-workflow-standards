# python-workflow-standards

Reusable GitHub Actions workflows for Python repositories.

## Provided workflows

- `.github/workflows/python-ci.yml`
- `.github/workflows/python-tests.yml`
- `.github/workflows/python-gitleaks.yml`
- `.github/workflows/python-release.yml`

## Usage

In a consumer repository:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    uses: Faerkeren/python-workflow-standards/.github/workflows/python-ci.yml@main
    with:
      python-version: "3.12"
      install-spec: ".[dev]"
      compile-files: "main.py src/my_pkg/__init__.py src/my_pkg/core.py"
```

```yaml
name: Tests

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  pytest:
    uses: Faerkeren/python-workflow-standards/.github/workflows/python-tests.yml@main
    with:
      python-versions: '["3.10","3.11","3.12","3.13"]'
      install-spec: ".[dev]"
      coverage-target: "src/my_pkg"
      coverage-threshold: 85
      install-node: false
```

```yaml
name: Secret Scan (Gitleaks)

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: "0 4 * * *"

permissions:
  contents: read

jobs:
  scan:
    uses: Faerkeren/python-workflow-standards/.github/workflows/python-gitleaks.yml@main
```

```yaml
name: Release

on:
  push:
    tags:
      - "v*.*.*"

permissions:
  contents: write

jobs:
  release:
    uses: Faerkeren/python-workflow-standards/.github/workflows/python-release.yml@main
```

## Notes

- Pin to a git tag (recommended) instead of `@main` for stricter supply-chain control.
- Keep required status check names consistent in consumer repos (`CI`, `Tests`, `Gitleaks`).
