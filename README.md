# Harborline Analytics

Data platform and department dashboards for Harborline Logistics, a fictional third-party logistics company. Practice
program; all data is simulated.

The simulator that produces the source data lives in its own folder (`harborline-lab`) and is not part of this repository.
epic link : http://localhost:8080/tracker/issue/DATA-1

## What's here

| Folder | What goes in it |
|---|---|
| `docs/adr/` | Architecture decision records, starting with `0001-platform.md` |
| `docs/metrics/` | Every metric definition agreed, with its owner |
| `docs/setup-notes.md` | Details of the installation and what went smooth and what not |
| `docs/dataset-build.md` | Details of the Dataset |


## How to run
1. Access this Link for get Started http://localhost:8080/handbook/getting-started.html#setup-file
2. install Python 3.12 (uv python install 3.12)
3. install pre-commit(uv tool install pre-commit)
4. Put Tools in PATH (uv tool update-shell)
5. Check if Python 3.12 is found  (uv python find 3.12)
6. Clone the repo and cd into it (git clone https://github.com/Omaramin960/harborline-analytics)
7. install the hooks (pre-commit install --install-hooks)
8. Run pre-commit checks (pre-commit run --all-files) it should be "Passed" or "Skipped"

note: if you ran the setup bat you can skip to step 8


## How work happens

One branch per ticket (`<type>/DATA-<n>-short-slug`), Conventional Commits carrying the ticket key, a pull request with
self-review, and `main` protected. Secrets never go in this repository: pre-commit scans every commit.


## Pre-commit hooks
This repo runs gitleaks (secrets), ruff (Python lint/format) and sqlfluff (SQL lint) on every commit.

See How to run, steps 3, 7 and 8

Don't bypass with `--no-verify` : a secret that reaches GitHub is a security incident, even in a private repo (Mei Tanaka's standard).

The hooks will also run in CI (P1.S5).

Note: sqlfluff dialect is provisional until the platform decision (P1.S2.T1).


See [CONTRIBUTING.md](CONTRIBUTING.md) for branch, commit and release rules.


## Architecture decisions
Significant design decisions are recorded as ADRs. See the [ADR index](docs/adr/README.md) for the list, status definitions and how to add one.
