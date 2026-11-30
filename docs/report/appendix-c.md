# Appendix C — Contributions from Git and GitHub

> Written by Duy Anh (W10-B3, #87) on 23/11/2026 and recounted with the same
> commands on `main` at `40aa237` on 30/11/2026, the submission day.

## C.1 What was counted, and how

*Table — What each counter counts and where it is read from.*

| Counter | How it is read | Source |
|---|---|---|
| Commits | Commits on `main` whose author is the member, **merge commits excluded** (a merge of `main` into a branch is not work) | `git log` |
| Span | Date of the member's first and last non-merge commit on `main` | `git log --date=short` |
| Files, lines | Sum of the per-file `+/−` of those commits, documentation included; a file touched by ten commits counts ten times | `git log --numstat` |
| Pull requests | PRs the member opened; *merged* and *still open* are the split of that number, so the two closed-without-merge PRs appear in neither | `gh pr list --state all` |
| PRs reviewed | Distinct PRs on which the member submitted at least one review | `gh search prs --reviewed-by` |
| Issues closed | Closed issues whose assignee is the member | `gh issue list --state all` |
| Manual runs | Rows of `tests/manual/runs.md` whose runner is the member | `tests/manual/runs.md` |

```bash
git log --no-merges --format='%ae' origin/main | sort | uniq -c
git log --no-merges --numstat --format='AUTHOR %an' --date=short origin/main
gh pr list --state all --limit 400 --json number,author,state,mergedAt
gh search prs --reviewed-by=<account> --repo <owner>/<repo> --limit 400 --json number
gh issue list --state all --limit 400 --json number,state,assignees
```

Three details decide the totals. Merge commits are left out, so the counts
describe authored work rather than integration. Members are counted by
e-mail address, not by name: Duy Anh committed both as `Duy Anh` and as
`Bùi Duy Anh` with the same address, and both count as his.
The run count is every row of the run log at that commit (128 runs; run 129, TC-33 on 28/11, was logged after the count).

## C.2 Counts per member

We first counted on 23/11 (`main` at `368ae91`). After that came the final
regression (runs 108–128) and the fixes of `v1.0.1` and `v1.0.2`, so on the
submission day we counted again with the same commands and the same formula.
The tables below are this final count, on `main` at `40aa237` (30/11/2026). The count was made before
this pull request for the final report (#326) was opened, so that pull request
and the reviews on it are not part of it.

*Table C.1 — Work per member, `main` at `40aa237`, 30/11/2026.*

| Member (role) | Commits | Span of commits | Files | Lines added | Lines removed | PRs opened | PRs merged | PRs open | PRs reviewed | Issues closed | Manual runs |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Võ Việt Tiến (A, leader) | 145 | 22/09 – 30/11 | 1 128 | 48 084 | 4 487 | 65 | 64 | 0 | 51 | 43 | 58 |
| Bùi Duy Anh (B) | 134 | 13/10 – 27/11 | 444 | 17 028 | 1 459 | 79 | 79 | 0 | 63 | 40 | 20 |
| Võ Hoàng Minh (C) | 85 | 12/10 – 30/11 | 378 | 13 377 | 593 | 52 | 51 | 0 | 99 | 31 | 50 |
| All three | 364 | 22/09 – 30/11 | 1 950 | 78 489 | 6 539 | 196 | 194 | 0 | 213 | 114 | 128 |

The spread between us is real: A wrote most of the documentation, set up the
data model and made the final fixes, B opened the most pull requests, and C
reviewed the most. Compared with 23/11, A's share grew because A ran most of
the final regression and made the `v1.0.1` and `v1.0.2` fixes.

## C.3 Contribution percentages

Each counter is turned into a share of its own total, so each column of
Table C.2 adds up to 100 %. No single counter describes a member's
contribution (C has the fewest commits but the most reviews), so the
percentage in Table C.3 is the mean of the member's five shares, each counter
weighing the same. We agreed on this formula on 23/11, before looking at the
numbers, and used it unchanged for the final count.

*Table C.2 — Share of each counter (%).*

| Member | Commits | PRs opened | PRs reviewed | Issues closed | Manual runs |
|---|---|---|---|---|---|
| Võ Việt Tiến (A) | 39.8 | 33.2 | 23.9 | 37.7 | 45.3 |
| Bùi Duy Anh (B) | 36.8 | 40.3 | 29.6 | 35.1 | 15.6 |
| Võ Hoàng Minh (C) | 23.4 | 26.5 | 46.5 | 27.2 | 39.1 |

*Table C.3 — Contribution, mean of the five shares.*

| Member | Mean | Contribution |
|---|---|---|
| Võ Việt Tiến (A) | 36.0 % | 36 % |
| Bùi Duy Anh (B) | 31.5 % | 31 % |
| Võ Hoàng Minh (C) | 32.5 % | 33 % |
| Total | 100.0 % | 100 % |

The percentages round to whole numbers, so the column adds to 100 exactly.

## C.4 What each member was responsible for

**Võ Việt Tiến (A, team leader).** Project setup and the parts every module
stands on: the TypeORM data source, the entities and the first migrations, the
seed data, the error format and the stock ledger that writes every movement
(BR03, BR05). His use cases are the medicine catalogue (UC01), suppliers
(UC02), goods receipts (UC03), stock lookup and batch history (UC04) and the
effective-dated prices (UC13, BR09). He drew the UI design, the wireframes
(design and as-built) and the LotOrder identity, wrote the plans, weekly
reports, README and most of the requirement and design documents, and edited
and assembled the final report.

**Bùi Duy Anh (B).** Prescriptions (UC05), dispensing (UC06), sales and the
billing of dispensings (UC07), returns (UC08) and the customer and prescriber
screens (UC14), with the rules behind them: the FEFO allocator and the expiry
policy (BR01, BR02), the prescription validator (BR04, BR07, BR10) and the
idempotent command path (FR-23). He wrote the business-rule scenarios, the
traceability matrix, the self-check appendix, the report chapter of his
functions, the library and licence list and this appendix, and merged most of
the team's pull requests in the last week.

**Võ Hoàng Minh (C).** Stock takes (UC09, BR08), low-stock alerts (UC10),
expiry, batch status and write-off (UC11) with the quarantine assessment and
the destruction record (FR-46/47, BR11), the stock movement report (UC12),
users and roles (UC15) and the sign-in path (UC16). He produced the
access-control matrix and its test (TC-53), regenerated the class diagram and
ERD from the code, wrote the run guide, the final submission checklist and the
testing chapter, ran the performance and backup checks (TC-29, TC-30), and
reviewed the largest number of pull requests.

## C.5 Signatures

We, the members of the group, confirm that the contribution table above
describes the work we did in this project.

*Table C.4 — Signatures.*

| Member | Role | Student ID | Typed signature | Date |
|---|---|---|---|---|
| Võ Việt Tiến | A, team leader | 2474802010391 | Võ Việt Tiến | 30/11/2026 |
| Bùi Duy Anh | B | 2474802010525 | Bùi Duy Anh | 30/11/2026 |
| Võ Hoàng Minh | C | 2474802010242 | Võ Hoàng Minh | 30/11/2026 |

![Figure C.1 — Handwritten signature of Bùi Duy Anh](figures/C01-signature-bui-duy-anh.png)

![Figure C.2 — Handwritten signature of Võ Hoàng Minh](figures/C02-signature-vo-hoang-minh.png)

![Figure C.3 — Handwritten signature of Võ Việt Tiến](figures/C03-signature-vo-viet-tien.png)

Each member signs after reading the final count in C.2 and C.3.
