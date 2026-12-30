# GitHub Actions: Fundamentals

## What it is
The automation service built into GitHub. Workflows are YAML files in `.github/workflows/` at the **repository root**. (This notes folder does not run anything.)

## Building blocks
`Event → Workflow → Jobs → Steps`

- **Event:** what starts the run.
- **Workflow:** one YAML file.
- **Job:** steps that run on one runner. Jobs run in parallel by default.
- **Step:** a shell command (`run`) or a reusable action (`uses`). Steps run in order.
- **Runner:** GitHub-hosted (fresh VM per job) or self-hosted (your machine).

## YAML basics
- Indent with spaces, never tabs.
- `key: value` is a mapping; `- item` is a list.
- `|` keeps a multi-line string.

## Example workflow (Java + Maven)
```yaml
name: Java CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - run: mvn -B verify
```

`checkout` is needed because the runner starts without your code. `-B` runs Maven in non-interactive mode.

## Common triggers
| Trigger | Use |
|---|---|
| `push` | Code pushed |
| `pull_request` | Check changes before merge |
| `workflow_dispatch` | Manual run button |
| `schedule` | Cron timing, in UTC by default |

`cron: '30 3 * * *'` means 03:30 UTC, which is 09:00 IST. Scheduled runs can be delayed.

## Filters
```yaml
on:
  push:
    paths: ['src/**', 'pom.xml']
```

## Reading a failed run
Open the **Actions** tab, pick the run, open the failed job and read the first real error, not only the last line.

## Check yourself
1. Why does each job need its own checkout?
2. What is the difference between `run` and `uses`?
