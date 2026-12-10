# Architecture Decision Records

We record significant architecture decisions here so the *why* survives after the people who made them move on.

## Index
| ADR | Title | Status | Date |
|---|---|---|---|
| — | _None yet. ADR-0001 (platform choice) is next._ | — | — |

## Status values
| Status | Meaning |
|---|---|
| **Proposed** | The decision is under discussion and the ADR can still be edited freely. |
| **Accepted** | The decision is agreed and in force; the file is not edited again except its Status line. |
| **Superseded** | A later ADR has replaced the decision; in the old file only the Status line changes, to `Superseded by ADR-XXXX`, and the new ADR's `Supersedes` field points back. |

## How to add an ADR
1. Copy `docs/adr/0000-template.md` to `docs/adr/NNNN-kebab-title.md`, using the next free number: four digits, zero-padded, never reused (e.g. `0001-platform.md`).
2. Fill it in with status **Proposed**.
3. Add a row for it to the index above.
4. Open a PR from a `docs/DATA-<n>-…` branch.
5. When the decision is agreed, set the status to **Accepted**, update the date, and update the index row.

## Superseding a decision
1. Write a new ADR as above, with `Supersedes: ADR-NNNN` in its header.
2. In the same PR, change only the old ADR's Status line to `Superseded by ADR-XXXX`.
3. Update both rows in the index.

## File naming
- `NNNN-kebab-title.md`: sequential four-digit number, assigned when the ADR is written, never reused.
- `0000-template.md` is the template, not a decision, so it sorts first and isn't listed in the index.

## Upcoming
Planned decisions, with the ticket that will produce each. When an ADR is written, add it to the index and remove it from this list.
- Data platform choice: DATA-12 (expected `0001-platform.md`)
- Ingestion strategy: DATA-22
- Modeling tool: DATA-25
- Connectivity: ticket TBD
- Infrastructure as code: ticket TBD
- Orchestration: ticket TBD
