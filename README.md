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

One branch per ticket (`feat/DATA-<n>-short-slug`), Conventional Commits carrying the ticket key, a pull request with
self-review, and `main` protected. Secrets never go in this repository: pre-commit scans every commit.
