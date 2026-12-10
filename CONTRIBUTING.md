# Contributing

## Branches
Branch from `main` and name the branch after its type, ticket key and a short summary:

    <type>/DATA-<n>-<short-kebab-summary>

e.g. `feat/DATA-1114-orders-ingestion`, `fix/DATA-2122-null-customer-ids`, `docs/DATA-980-adr-template`.
Everything reaches `main` through a pull request. No direct pushes.

## Commit messages
We use Conventional Commits. Every commit carries the ticket key, so any change can be traced back to the request that caused it.

    <type>(DATA-<n>): <imperative summary, lower case, no full stop>

    [optional body: what and why, not how]

    [optional footer: BREAKING CHANGE: …]

The **scope is always the ticket key**. A commit without one doesn't belong in a PR.

| Type | Use for |
|---|---|
| `feat` | new capability (pipeline, model, dashboard, hook) |
| `fix` | bug fix |
| `docs` | documentation only, including ADRs |
| `refactor` | code change with no behaviour change |
| `test` | adding or fixing tests |
| `chore` | tooling, config, dependencies |
| `ci` | CI pipeline changes |

Examples:

    feat(DATA-1114): add incremental load for orders
    fix(DATA-2122): drop rows with null customer_id before join
    chore(DATA-1220): pin pre-commit hook versions

A breaking change adds `!` after the scope (`feat(DATA-300)!: …`) and a `BREAKING CHANGE:` footer.

## Pull requests
- Use the PR template. "What and why" states the business reason and links the stakeholder conversation if there was one.
- Self-review your own diff before requesting review: no scratch files, secrets or customer data.
- All checks green before merge (pre-commit locally now; CI runs the same hooks once it's set up (P1.S5)).
- Add a line to `CHANGELOG.md` under **Unreleased** in the same PR, unless the change is invisible to users of the repo (e.g. a typo fix).
- Link the PR from the ticket.

## Versioning and releases
We use Semantic Versioning. While the platform is pre-1.0:

- **One release tag per project.** Each project in the program ends with exactly one tag on `main`. This project ends with **`v0.1.0`**, the next with `v0.2.0`, and so on.
- **Patch releases** (`v0.1.1`) are only for fixes that must ship between projects.
- **`v1.0.0`** is reserved for the first production-ready release, by agreement with the stakeholders.

Tags are annotated and created from `main` after the final PR is merged:

    git tag -a v0.1.0 -m "v0.1.0: <project name>"
    git push origin v0.1.0

## CHANGELOG
`CHANGELOG.md` is kept by hand in [Keep a Changelog](https://keepachangelog.com/) format.

- Every PR adds its entries under `## [Unreleased]`, grouped as Added / Changed / Deprecated / Removed / Fixed / Security, with the ticket key, e.g. `- Pre-commit hooks for secrets and lint (DATA-1222)`.
- At release, rename `[Unreleased]` to `[0.1.0] - YYYY-MM-DD`, add a fresh empty `[Unreleased]` above it, and commit that in the release PR (`chore(DATA-<n>): release v0.1.0`) before tagging.
